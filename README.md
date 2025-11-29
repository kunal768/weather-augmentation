# Weather Augmentation Framework

A Python-based framework for applying weather effects (Overcast, Fog, Rain, Snow) to images using Keras/TensorFlow and image processing libraries.

## Features

- **Overcast Effect**: Reduces brightness and saturation, shifts color balance toward cooler tones
- **Fog Effect**: Multi-scale noise-based fog with controllable intensity and density
- **Rain Effect**: Diagonal streaks with motion blur and atmospheric darkening
- **Snow Effect**: White flakes with color temperature cooling

## Requirements

- Python 3.7+
- TensorFlow/Keras
- NumPy
- OpenCV
- Matplotlib
- Pillow

## Installation

```bash
pip install tensorflow numpy opencv-python matplotlib Pillow
```

## Usage

1. Open `weather_augmentation_framework.ipynb` in Jupyter Notebook
2. Run all cells to generate augmented samples
3. Individual images and comparison plot will be saved automatically

## Examples

### Comparison View

![Weather Augmentation Comparison](images/weather_augmentation_comparison.png)

### Individual Effects

#### Original Image
![Original Image](images/original.jpg)

#### Base Image
![Base Image](images/base_image.jpg)

#### Overcast Effect
![Overcast Effect](images/overcast.jpg)

#### Light Fog Effect
![Light Fog Effect](images/light_fog.jpg)

#### Intense Fog Effect
![Intense Fog Effect](images/intense_fog.jpg)

#### Heavy Rain Effect
![Heavy Rain Effect](images/heavy_rain.jpg)

#### Snow Effect
![Snow Effect](images/snow.jpg)

## Output

All generated images are saved in the `images/` folder:
- `original.jpg` - Base input image
- `base_image.jpg` - Base image used for augmentation
- `overcast.jpg` - Overcast effect
- `light_fog.jpg` - Light fog effect
- `intense_fog.jpg` - Intense fog effect
- `heavy_rain.jpg` - Heavy rain effect
- `snow.jpg` - Snow effect
- `weather_augmentation_comparison.png` - Side-by-side comparison

## API

```python
from weather_augmentation_framework import WeatherAugmentor

augmentor = WeatherAugmentor()

# Apply effects
overcast_img = augmentor.apply_overcast(image, intensity=0.7)
fog_img = augmentor.add_fog(image, intensity=0.5, density=0.3)
rain_img = augmentor.add_rain(image, intensity=0.6, angle=45, drop_density=0.3)
snow_img = augmentor.add_snow(image, intensity=0.5, flake_size_range=(2, 8))
```

## License

MIT License

