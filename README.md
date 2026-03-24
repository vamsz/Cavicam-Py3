# Cavicam-Py3

Python 3 port of [Cavicapture](https://github.com/OpenSourceOV/cavicapture) for xylem cavitation imaging on Raspberry Pi.

Migrated from Python 2 + `picamera` to **Python 3 + `picamera2`** (libcamera stack).

## Quick Start

See [instructions.md](./instructions.md) for full usage and configuration details.

```bash
# Capture images
sudo python3 cavicapture.py --config /home/pi/cavicapture/example_config.ini

# Generate a preview image
sudo python3 cavicapture.py --config /home/pi/cavicapture/example_config.ini --preview

# Process captured images
python3 caviprocess.py --config /home/pi/cavicapture/example_config.ini
```

## Installation

```bash
sudo apt-get update
sudo apt-get install -y python3-opencv python3-picamera2 python3-numpy python3-matplotlib
cd ~/
git clone https://github.com/vamsz/Cavicam-Py3.git
cd Cavicam-Py3
```

## References

- [OpenSourceOV](https://github.com/OpenSourceOV)
- [CaviCams - Xylem Cavitation Imaging](https://cavicams.com/xylem-cavitation-imaging/)
- [OpenSourceOV Capture Software](https://www.opensourceov.org/capture/)

## License

See [LICENSE](./LICENSE) for details.
