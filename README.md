# Two-Way Slab Design Calculator (ACI Moment Coefficient Method)

A free Excel tool for designing two-way RC slabs supported on beams, using the moment coefficient method (ACI 318-63 Method 3). Enter your panel sizes and loads, and it gives you the moments, steel area and bar spacing for every panel. No software other than Excel is needed.

**Author:** Md Mohiuddin, Department of Civil Engineering, East West University, Dhaka

![Results sheet](results_screenshot.png)

## What it does
For each slab panel the calculator:
- finds m = la/lb and reads the moment coefficients for the panel's edge condition (case 1 to 9), interpolating between table rows
- computes factored loads (wu = 1.2D + 1.6L) and the positive and negative moments in both directions
- takes the negative moment at a discontinuous edge as 1/3 of the positive moment
- computes the required steel, checks minimum steel and maximum spacing, and gives the bar spacing
- checks minimum slab thickness (perimeter/180) and one-way shear

## How to use
1. Download `Two_Way_Slab_Design_Calculator.xlsx`.
2. Open the **Inputs** sheet and edit only the blue cells on a yellow background: f'c, fy, slab thickness, cover, bar size, floor finish and live load.
3. Enter one row per panel: name, case (1 to 9), the two clear spans, partition load and live load.
4. Read the answers on the **Results** sheet. The **Design** sheet shows every step of the calculation.

The **Instructions** sheet explains the panel cases and the design basis.

## Sheets
| Sheet | What it holds |
|---|---|
| Instructions | How to use, panel cases, design basis and limitations |
| Inputs | Material data, slab data and the panel table |
| Results | Bar size and spacing for each panel, thickness and shear checks |
| Design | Every step: coefficients, loads, moments, steel area, spacing |
| Coefficients | ACI Method 3 coefficient tables (Nilson, *Design of Concrete Structures*, 12th ed., Tables 12.3 to 12.6) |

## Worked example and verification
The file comes pre-filled with the 8 typical-floor panels of my CE 410 project (G+2 residential building, Uttar Badda, Dhaka; f'c = 4 ksi, fy = 60 ksi, h = 5 in). All 48 interpolated coefficients and all moments and steel areas match the original hand calculation, with differences below 0.01%.

## Limitations
- Only for panels supported on stiff beams on all four sides, under uniform load, with m = la/lb between 0.5 and 1.0. Panels with m < 0.5 are flagged as one-way slabs.
- Deflection, crack control and bar cut-off points are not checked.
- This is a learning tool. Any design used for real construction must be checked by a qualified engineer.

## Notes on the coefficient tables
The coefficient tables were typed from class copies of Nilson's 12th edition. A few clear typing errors in those copies were corrected (listed on the Instructions sheet). If you find a value that differs from the textbook, please open an issue.

## Contributing
Found a bug or want a new feature (SI units, one-way slabs, deflection check)? Open an issue or a pull request.

## License
MIT License. You're free to use and change it; please give credit.
