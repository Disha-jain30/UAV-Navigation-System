# Hogwards Drone GPS Geolocation

This project geolocates drone video frames by matching them to a GeoTIFF reference map using computer vision techniques.

## Setup

### Windows

1. Create and activate virtual environment:
```bash
setup_venv.bat
```

Or manually:
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Linux/Mac

1. Create and activate virtual environment:
```bash
chmod +x setup_venv.sh
./setup_venv.sh
```

Or manually:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Jupyter Notebook Setup

After setting up the virtual environment, install the Jupyter kernel:

```bash
# Activate virtual environment first
.venv\Scripts\activate  # Windows
# or
source .venv/bin/activate  # Linux/Mac

# Install kernel
python -m ipykernel install --user --name=hogwards-drone --display-name "Python (HogwardsDrone)"
```

Then select the "Python (HogwardsDrone)" kernel in your Jupyter notebook.

## Usage

1. Open `notebook.ipynb` in Jupyter
2. Select the "Python (HogwardsDrone)" kernel
3. Run all cells to process the video and generate GPS coordinates

## Output

- `data/annotated_output.mp4`: Video with overlaid actual and predicted GPS coordinates
- `data/gps_results.csv`: CSV file with all GPS predictions and actual coordinates

## Dependencies

- opencv-python: Video processing and feature matching
- opencv-contrib-python: SIFT feature detector support
- numpy: Array operations
- pandas: Data export
- matplotlib: Visualization
- tifffile: GeoTIFF reading
- jupyter: Notebook interface


