# Michelson Interferometer Simulation

A Python simulation of the fringe pattern in a Michelson interferometer. The mirror distance, mirror tilt and source wavelength can all be changed.

![Rings collapsing as the mirror moves](images/michelson_fringe_animation.gif)

*Rings moving inwards as one mirror is moved at constant velocity.*

## The basic idea

A beam splitter sends light down two arms. Each beam reflects off a mirror, comes back, and the two recombine on a screen. Where they arrive in step the screen is bright; where they arrive out of step it is dark, much like two sets of ripples on a pond adding up or cancelling out. Moving a mirror by half a wavelength shifts the pattern by one full fringe, so the interferometer can measure very small distances. The same principle is used in precision metrology, in Fourier-transform spectrometers and, at kilometre scale, in LIGO.

## Model

For two beams of intensity $I_1$ and $I_2$ with path difference $\Delta$:

$$I = I_1 + I_2 + 2\sqrt{I_1 I_2}\,\cos\left(\frac{2\pi}{\lambda}\Delta\right)$$

At a point $(x, y)$ on a screen at distance $L$, with mirror separation $d$ and mirror M2 tilted by $\alpha$:

$$\Delta = \frac{2dL}{\sqrt{x^2 + y^2 + L^2}} + x\sin(2\alpha)$$

Unless stated otherwise: $\lambda$ = 633 nm, $d$ = 500.07 µm, $L$ = 1 m, $I_1 = I_2 = 1$, on a 10 cm × 10 cm screen.

## Results

### 1. Intensity against mirror distance

The intensity at a fixed point repeats every $\lambda/2$ of mirror movement.

<img src="images/intensity_vs_d.png" width="450">

### 2. Circular fringes

<img src="images/circular_fringes.png" width="400">

**Check:** the centre is bright here, so the ring radii should grow as $\sqrt{n}$. The ratio of the second to the first bright ring radius comes out as 1.41422, against $\sqrt{2}$ = 1.41421.

### 3. Moving mirror

The animation at the top reduces $d$ by about 0.52 µm over 100 frames.

### 4. Tilted mirror

| With lens (α = 0.02 mrad) | Without lens (α = 0.04 mrad) |
|:---:|:---:|
| <img src="images/tilt_with_lens.png" width="380"> | <img src="images/tilt_without_lens.png" width="380"> |
| Curved fringes, centre shifted | Straight fringes |

Tilting M2 at constant angular velocity with $d$ fixed:

![Fringes as the mirror tilts](images/michelson_tilt_animation.gif)

### 5. Sodium doublet

Sodium light has two close wavelengths, 589.0 nm and 589.6 nm. The intensities from each are added, because the cross term between two different wavelengths averages out over time.

| Fringe pattern | Fringe visibility against $d$ |
|:---:|:---:|
| <img src="images/sodium_doublet.png" width="380"> | <img src="images/sodium_visibility.png" width="380"> |

The two patterns drift in and out of step as $d$ changes, so the visibility rises and falls.

**Check:** using $\Delta\lambda = \lambda_a\lambda_b / (2 \times \text{period})$, the spacing between visibility peaks gives 0.599 to 0.603 nm, against the 0.6 nm put in.

## Running it

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook michelson.ipynb
```

Run the cells from top to bottom. The two animation cells take the longest, and each writes a full-size GIF of roughly 45 MB beside the notebook. The GIFs in `images/` are smaller copies.

## Files

| File | Contents |
|---|---|
| `michelson.ipynb` | All simulation code, with outputs |
| `images/` | Figures and animations used in this README |
| `requirements.txt` | Python packages needed |
| `LICENSE` | MIT License |

## Planned next

- White light and LED sources
- A virtual measurement: a simulated photodiode with noise and vibration, plus a fringe counter
- A small Fourier-transform spectrometer that recovers the source spectrum from the mirror scan

## Author

Sai Anishram S, Engineering Physics, Indian Institute of Space Science and Technology (IIST)

## License

[MIT](LICENSE)
