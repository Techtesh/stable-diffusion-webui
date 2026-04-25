# Run locally

## 1. Prepare the machine and model

Install Git and Python 3.10 (the upstream-tested Windows version is
[3.10.6](https://www.python.org/downloads/release/python-3106/)). On Windows,
enable **Add Python to PATH** during installation. On Linux, install Python's
`venv` module, `wget`, `libGL`, and GLib using your distribution's package manager;
see the [upstream installation instructions in this README](README.md#automatic-installation-on-linux).
On Apple Silicon, use a native ARM64 Python 3.10 installation.

For Windows or Linux with an NVIDIA GPU, install a working NVIDIA driver first;
`nvidia-smi` should list the GPU. AMD and Intel users should follow the
[hardware-specific installation guides](README.md#installation-and-running).

Clone this fork, or enter your existing checkout:

```shell
git clone https://github.com/Techtesh/stable-diffusion-webui.git
cd stable-diffusion-webui
```

Copy a downloaded Stable Diffusion 1.x or SDXL `.safetensors` checkpoint into
`models/Stable-diffusion/`. Create the directory if needed. A checkpoint contains
the image-generation model weights; the repository does not include them.
Allow several GB of disk space for the model and Python dependencies, and an
internet connection for the first launch.

## 2. Start the web UI

The launcher currently points to an unavailable `Stability-AI/stablediffusion`
repository. The commands below override its URL with the
[w-e-w mirror](https://github.com/w-e-w/stablediffusion), which contains the
[exact commit pinned by this fork](https://github.com/w-e-w/stablediffusion/commit/cf1d67a6fd5ea1aa600c4df58e5b47da45f6bdbf).
Run the appropriate commands from the repository directory each time you launch.

### Windows with NVIDIA (PowerShell)

```powershell
python --version
git --version
$env:STABLE_DIFFUSION_REPO = "https://github.com/w-e-w/stablediffusion.git"
.\webui-user.bat
```

Check that `python --version` reports 3.10 before launching. If another Python
version is selected, set `PYTHON` in `webui-user.bat` to the full path of your
Python 3.10 executable, for example:

```bat
set PYTHON=C:\Python310\python.exe
```

### Linux with NVIDIA (Bash)

```bash
python3.10 --version
git --version
export STABLE_DIFFUSION_REPO="https://github.com/w-e-w/stablediffusion.git"
python_cmd=python3.10 ./webui.sh
```

Run as your normal user. The script creates and manages `venv/` automatically.

### Apple Silicon (Terminal)

```bash
python3.10 --version
git --version
export STABLE_DIFFUSION_REPO="https://github.com/w-e-w/stablediffusion.git"
python_cmd=python3.10 ./webui.sh
```

The launcher loads the Apple Silicon settings from `webui-macos-env.sh`.

Wait for dependency installation and model loading to finish, then open the
local URL printed in the terminal, normally <http://127.0.0.1:7860>.
In **txt2img**, select your checkpoint, enter a prompt, and click **Generate**.
For a first check with an SD 1.5 model, use 512 x 512, batch size 1, and 20 steps.
Images are saved under `outputs/`. Press `Ctrl+C` in the terminal to stop.

If you run out of GPU memory, reduce resolution and batch size. For NVIDIA,
you can also set `COMMANDLINE_ARGS` in `webui-user.bat` or `webui-user.sh` to
`--medvram` (or `--medvram-sdxl` for SDXL only), then restart.

The [influencer list](INFLUENCERS.md) is empty for now. It is a planning document;
the web UI does not read it or automatically generate its entries.
