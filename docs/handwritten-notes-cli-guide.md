# Handwritten Notes CLI — Setup Guide

A step-by-step guide to setting up a CLI tool that reads your handwritten notes (from photos or scans), makes them searchable, and runs on AWS.

You take a photo of your notes, feed it to the tool, and later search across all your notes with natural language like `notes search "meeting about the budget"`. It works even if you never wrote the word "budget" — it finds notes by meaning, not just keywords.

## Table of Contents

1. [How It Works](#how-it-works)
2. [Prerequisites](#prerequisites)
3. [Step 1: Set Up AWS](#step-1-set-up-aws)
4. [Step 2: Install System Dependencies](#step-2-install-system-dependencies)
5. [Step 3: Install the Notes CLI](#step-3-install-the-notes-cli)
6. [Step 4: Configure](#step-4-configure)
7. [Step 5: Ingest Your First Note](#step-5-ingest-your-first-note)
8. [Step 6: Search Your Notes](#step-6-search-your-notes)
9. [Step 7: Set Up Watch Mode (Optional)](#step-7-set-up-watch-mode-optional)
10. [Step 8: Give Friends Access (Optional)](#step-8-give-friends-access-optional)
11. [Upgrading to a Better OCR Backend](#upgrading-to-a-better-ocr-backend)
12. [Command Reference](#command-reference)
13. [Troubleshooting](#troubleshooting)

---

## How It Works

```
Photo of handwritten note
  → OCR reads the text from the image
  → Text gets converted to a numeric "embedding" (a vector that captures meaning)
  → Stored in a vector database (ChromaDB)

Later: "notes search 'project deadlines'"
  → Your query gets embedded the same way
  → Database finds notes with similar meaning
  → Results displayed with snippets and metadata
```

The OCR step has three possible backends depending on how much horsepower you have:

| Backend | RAM Needed | Quality | Best For |
|---------|-----------|---------|----------|
| **Tesseract** | ~50 MB | Good for clean handwriting | Free-tier EC2 (`t2.micro`) |
| **EasyOCR** | ~300 MB | Better with messy handwriting | Small instance (`t3.medium`) |
| **llama-server** (multimodal LLM) | ~1.5 GB+ | Best — also summarizes and tags notes | Larger instance (`c5.xlarge`+) |

This guide starts with Tesseract on the free tier. You can upgrade later without losing any data.

---

## Prerequisites

- An AWS account (free tier eligible)
- A local terminal with SSH
- Photos/scans of handwritten notes (`.jpg`, `.png`, `.webp`, `.bmp`, or `.tiff`)

---

## Step 1: Set Up AWS

### 1a. Create a VPC

If you don't already have a default VPC (most accounts do), create one:

1. Go to **VPC** in the AWS console
2. Click **Create VPC**
3. Choose **VPC and more** (this creates subnets and an internet gateway for you)
4. Name it something like `notes-vpc`
5. Use the defaults (one public subnet is all you need)
6. Click **Create VPC**

### 1b. Launch an EC2 Instance

1. Go to **EC2** > **Launch Instance**
2. **Name**: `notes-server`
3. **AMI**: Ubuntu 24.04 LTS (free tier eligible)
4. **Instance type**: `t2.micro` (free tier — 1 vCPU, 1 GB RAM)
5. **Key pair**: Create a new one or select an existing SSH key pair. Download the `.pem` file and keep it safe.
6. **Network settings**:
   - Select your VPC
   - Select the public subnet
   - **Auto-assign public IP**: Enable
   - **Security group**: Create a new one:
     - Allow **SSH (port 22)** from **My IP** (restricts access to your current IP)
7. **Storage**: 20 GB gp3
8. Click **Launch Instance**

### 1c. Connect to Your Instance

```bash
# Make your key file private (required by SSH)
chmod 400 ~/path/to/your-key.pem

# Connect
ssh -i ~/path/to/your-key.pem ubuntu@<your-instance-public-ip>
```

You should now be at a terminal on your EC2 instance.

---

## Step 2: Install System Dependencies

Run these on your EC2 instance:

```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Install Tesseract OCR
sudo apt install -y tesseract-ocr

# Install Python and pipx
sudo apt install -y python3 python3-pip python3-venv pipx
pipx ensurepath

# Reload your shell so pipx is on PATH
source ~/.bashrc
```

Verify Tesseract is working:

```bash
tesseract --version
```

---

## Step 3: Install the Notes CLI

```bash
# Clone the project (replace with actual repo URL)
git clone <repo-url> ~/notes
cd ~/notes

# Install the CLI
pipx install .
```

Verify it's installed:

```bash
notes --help
```

You should see the list of available commands.

---

## Step 4: Configure

Create a config file so you don't have to pass flags every time:

```bash
mkdir -p ~/.config/notes
```

Create `~/.config/notes/config.toml`:

```toml
# Which OCR backend to use: "tesseract", "easyocr", or "llama"
backend = "tesseract"

# Where to store the vector database
db_path = "~/.local/share/notes/chroma"

# (Only needed if using the llama backend)
# llama_url = "http://localhost:8080"

# Default directory for watch mode (optional)
# watch_dir = "~/scans"
```

---

## Step 5: Ingest Your First Note

First, get a note image onto the server. From your local machine:

```bash
# Copy an image to the server
scp -i ~/path/to/your-key.pem photo.jpg ubuntu@<your-instance-ip>:~/
```

Then on the server:

```bash
# Ingest a single image
notes ingest ~/photo.jpg
```

You should see output like:

```
Ingested: photo.jpg (id: a1b2c3)
  Text: "Pick up groceries, call dentist, finish report by Friday..."
```

To ingest a whole folder of images at once:

```bash
# Copy a folder to the server
# (from your local machine)
scp -i ~/path/to/your-key.pem -r ~/my-notes/ ubuntu@<your-instance-ip>:~/scans/

# Ingest all images in the folder
# (on the server)
notes ingest ~/scans/
```

---

## Step 6: Search Your Notes

```bash
# Semantic search — finds notes by meaning, not exact words
notes search "grocery list"

# Filter by date
notes search "meeting notes" --date 2026-03

# Limit results
notes search "project deadlines" --limit 3

# Get JSON output (for scripting)
notes search "budget" --json
```

Example output:

```
[a1b2c3] 2026-03-15 — (tesseract)
  "Pick up groceries, call dentist, finish report by Friday..."

[d4e5f6] 2026-03-02 — (tesseract)
  "Grocery run: milk, eggs, bread, coffee filters..."
```

### Other Useful Commands

```bash
# List all ingested notes
notes list

# List notes from a specific month
notes list --date 2026-03

# View a specific note's full text and metadata
notes show a1b2c3

# Delete a note
notes delete a1b2c3
```

---

## Step 7: Set Up Watch Mode (Optional)

Watch mode monitors a folder and automatically ingests new images as they appear.

```bash
# Create a scans directory
mkdir -p ~/scans

# Start watching (runs in foreground)
notes watch ~/scans/
```

Now whenever you `scp` a new image into `~/scans/`, it gets ingested automatically.

To run watch mode in the background, you can use `tmux`:

```bash
# Start a tmux session
tmux new -s notes-watch

# Start watch mode
notes watch ~/scans/

# Detach: press Ctrl+B, then D
# Reattach later: tmux attach -t notes-watch
```

Or create a systemd service for it to start on boot:

```bash
sudo tee /etc/systemd/system/notes-watch.service << 'EOF'
[Unit]
Description=Notes watch mode
After=network.target

[Service]
Type=simple
User=ubuntu
ExecStart=/home/ubuntu/.local/bin/notes watch /home/ubuntu/scans
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable --now notes-watch
```

---

## Step 8: Give Friends Access (Optional)

Create a user account for each friend and add their SSH public key:

```bash
# Create a user
sudo adduser --disabled-password friend-name

# Add their SSH key
sudo mkdir -p /home/friend-name/.ssh
sudo tee /home/friend-name/.ssh/authorized_keys << 'EOF'
ssh-rsa AAAA... (their public key here)
EOF
sudo chown -R friend-name:friend-name /home/friend-name/.ssh
sudo chmod 700 /home/friend-name/.ssh
sudo chmod 600 /home/friend-name/.ssh/authorized_keys
```

Add their IP to the security group:

1. Go to **EC2** > **Security Groups** in the AWS console
2. Select your instance's security group
3. Edit **Inbound rules** > **Add rule**
4. SSH, port 22, source: their IP address
5. Save

They can then connect and use the CLI:

```bash
ssh friend-name@<your-instance-ip>
notes search "meeting notes"
```

Everyone shares the same database, so notes ingested by anyone are searchable by everyone.

---

## Upgrading to a Better OCR Backend

Your existing notes stay in the database — no migration needed. Just change the backend for future ingestions.

### Upgrade to EasyOCR

Requires at least a `t3.medium` instance (~4 GB RAM).

1. **Resize the instance**: Stop the instance in the AWS console, change instance type to `t3.medium`, start it again.
2. **Install EasyOCR**:
   ```bash
   pipx inject notes easyocr
   ```
3. **Update config** (`~/.config/notes/config.toml`):
   ```toml
   backend = "easyocr"
   ```

### Upgrade to llama-server (Multimodal LLM)

Requires at least a `c5.xlarge` instance (~8 GB RAM). This gives you the best quality — the LLM can read messy handwriting, generate summaries, and auto-tag your notes.

1. **Resize the instance**: Stop, change to `c5.xlarge`, start.
2. **Install llama.cpp**:
   ```bash
   # Build llama.cpp from source
   git clone https://github.com/ggerganov/llama.cpp.git
   cd llama.cpp && make -j$(nproc)
   ```
3. **Download a model** (e.g., Qwen 2.5-VL 3B quantized):
   ```bash
   # Download a GGUF model file (check Hugging Face for latest)
   mkdir -p ~/models
   # (download your chosen model to ~/models/)
   ```
4. **Start llama-server**:
   ```bash
   ./llama.cpp/llama-server \
     -m ~/models/your-model.gguf \
     --host 0.0.0.0 --port 8080
   ```
5. **Update config** (`~/.config/notes/config.toml`):
   ```toml
   backend = "llama"
   llama_url = "http://localhost:8080"
   ```

---

## Command Reference

| Command | Description |
|---------|-------------|
| `notes ingest <path>` | Ingest an image or all images in a directory |
| `notes search "query"` | Semantic search across all notes |
| `notes list` | List all ingested notes |
| `notes show <id>` | Show full text and metadata for a note |
| `notes delete <id>` | Delete a note |
| `notes watch <dir>` | Watch a directory and auto-ingest new images |

### Global Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--backend` | `tesseract` | OCR backend: `tesseract`, `easyocr`, or `llama` |
| `--llama-url` | `http://localhost:8080` | llama-server URL (llama backend only) |
| `--db-path` | `~/.local/share/notes/chroma` | Database location |
| `--json` | off | Output as JSON |
| `--verbose` / `-v` | off | Debug logging |
| `--config` | `~/.config/notes/config.toml` | Config file path |

### Search Flags

| Flag | Example | Description |
|------|---------|-------------|
| `--date` | `2026-03` | Filter by ingestion date |
| `--tag` | `"budget"` | Filter by tag (llama backend only) |
| `--limit` | `10` | Max results (default: 5) |
| `--threshold` | `0.7` | Minimum similarity score |

---

## Troubleshooting

### "notes: command not found"

Make sure pipx's bin directory is on your PATH:

```bash
pipx ensurepath
source ~/.bashrc
```

### "Tesseract not found" or "Reader backend unavailable"

Install the system package:

```bash
sudo apt install -y tesseract-ocr
```

### "Connection refused" (llama backend)

llama-server isn't running. Start it:

```bash
./llama.cpp/llama-server -m ~/models/your-model.gguf --host 0.0.0.0 --port 8080
```

### Poor OCR quality

- Make sure images are well-lit and in focus
- Crop to just the handwritten area (less background noise)
- Try upgrading to EasyOCR or the llama backend for better results

### "Already ingested" message

The same image was already processed (detected by file hash). If you want to re-ingest it, delete the old entry first:

```bash
notes delete <id>
notes ingest photo.jpg
```

### Can't connect via SSH

- Check that your IP is in the security group's inbound rules
- Verify the instance is running in the AWS console
- Make sure you're using the right key file and username (`ubuntu` for Ubuntu AMIs)
