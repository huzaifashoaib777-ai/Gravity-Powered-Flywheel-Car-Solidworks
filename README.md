# Gravity-Powered Flywheel Car — Dynamics, 2D Simulator & 3D SolidWorks Assembly

**Course:** ME-213 Engineering Dynamics (MTS 47-B)  
**Institution:** Department of Mechatronics Engineering, CEME, NUST  
**Supervisor:** Dr. Faisal  
**Team Members:** Huzaifa Shoaib, Muhammad Hassan, Mudassar Ahmad, Haider Ali

An end-to-end engineering project combining **physical prototype fabrication**, **analytical Newtonian & work-energy modelling**, an **interactive 2D HTML/JavaScript physics simulator**, and a **1:1 scale 3D SolidWorks 2026 kinematic assembly** of a gravity-powered flywheel car.

## How It Works

A falling $1.00\text{ kg}$ weight unwinds a string from the rear driven axle over a tower-mounted ball-bearing pulley and flywheel rotor, converting gravitational potential energy into forward rolling motion. One axle revolution unwinds $2\pi r$ of string while advancing the vehicle by $2\pi R$, producing a mechanical advantage ratio $k = r / R = 0.1231$.

## Governing Equations & Dynamic Performance

$$a = \frac{g(k m - \mu_r M - \mu_r m)}{M + k^2 m - \mu_r k m}, \qquad T = m(g - ka), \qquad F_t = Tk, \qquad f_r = \mu_r (Mg + T)$$

**Design Case:** $m = 1.00\text{ kg}$, $M = 1.50\text{ kg}$, $r = 4\text{ mm}$, $R = 32.5\text{ mm}$, $h = 0.40\text{ m}$, $\theta = 69.9^\circ$, $\mu_k = 0.70$, $\mu_r = 0.03$.

| Parameter / Output | Formula / Basis | Computed Value |
| :--- | :--- | :--- |
| **Winding-to-Tyre Ratio ($k$)** | $r / R = 4 / 32.5$ | `0.1231` |
| **String Tension ($T$)** | $m(g - ka)$ (`9.81 N` static) | `9.77 N` |
| **String Force Components** | $T\cos 69.9^\circ$ (fwd) / $T\sin 69.9^\circ$ (vert) | `3.36 N` / `9.17 N` |
| **Ground Normal Reaction ($N$)** | $Mg + T$ | `24.49 N` |
| **Tyre Thrust ($F_t$) vs. Grip Limit** | $Tk$ vs. $\mu_k N / 2$ (SF $\approx 7$) | `1.203 N` vs. `8.57 N` |
| **Rolling Resistance ($f_r$)** | $\mu_r N$ | `0.735 N` |
| **Powered Acceleration ($a$)** | $(F_t - f_r)/M$ | `0.312 m/s²` |
| **Powered Phase ($s_1, t_1, v_1$)** | $s_1 = h/k$, $t_1 = \sqrt{2s_1/a}$, $v_1 = at_1$ | `3.25 m`, `4.56 s`, `1.42 m/s` (`5.13 km/h`) |
| **Tyre Angular Kinematics ($\omega_1, \alpha$)** | $v_1/R$ and $a/R$ | `43.8 rad/s` (`418 rpm`), `9.60 rad/s²` |
| **Coasting Phase ($s_2, t_2$)** | Deceleration $-\mu_r g = -0.294\text{ m/s}^2$ | `3.45 m` in `4.84 s` (**Total:** `6.70 m` in `9.40 s`) |
| **Work-Energy Balance ($mgh = 3.924\text{ J}$)** | Car KE (`1.521 J`) + Weight KE (`0.015 J`) + Loss (`2.389 J`) | `3.925 J` (closes within `0.001 J`; `39%` KE / `61%` loss) |

## 3D SolidWorks CAD Assembly (1:1 Scale)

Built in **SolidWorks 2026** from **11 unique `.SLDPRT` files (22 total instances)** matching the physical prototype:

| File Name | Component | Key Dimensions (mm) |
| :--- | :--- | :--- |
| `Flywheel_Car_Final_Assembly.SLDASM` | Top-Level Assembly | 22 instances, `45:140` rear-to-flywheel gear mate & `1:1` axle sync |
| `chasis.SLDPRT` | Lightened Chassis | `300 × 350 × 15`, central cutout (`50 mm` walls, `R50` stress-relief fillets) |
| `left tower.SLDPRT` | Left Tower | `36 × 17 × 198` wooden vertical support (`~0.50 m` pulley height) |
| `right tower.SLDPRT` | Right Tower | `36 × 17 × 198` wooden vertical support |
| `Pillar_Support_Base.SLDPRT` | Horizontal Crossbar | `220 × 50 × 17` structural cross-member |
| `Support_Pillar.SLDPRT` | Truss Struts (×2) | `17 × 17 × 158` with `Ø5.2` top U-slots (prevents top-axle sag under `19 N` load) |
| `Ball_Bearing.SLDPRT` | Ball Bearings (×6) | `Ø22` OD × `Ø5` ID × `7` width |
| `Lower_Axle.SLDPRT` | Front & Rear Axles (×2) | `Ø5 × 310` steel shafts |
| `Top_Wheel_Axle.SLDPRT` | Upper Pulley Axle | `Ø5 × 360` steel shaft |
| `Tyre_Wheel.SLDPRT` | Rubber Tyres (×4) | `Ø65 × 26` (`R = 32.5 mm`), 24-block tread |
| `Small_Driving_Wheel.SLDPRT` | Drive & Pulley Wheels (×2) | `Ø45 × 18` treaded pulley/drive wheels |
| `Top_Large_Flywheel.SLDPRT` | Upper Flywheel Rotor | `Ø140 × 26` concentric flywheel |

## How to Open & Simulate

1. **3D SolidWorks Kinematics:** Download all `.SLDPRT` files and `Flywheel_Car_Final_Assembly.SLDASM` into one local folder, open the `.SLDASM` in SolidWorks, and rotate any wheel or the top flywheel to verify the `45:140` coupled motion and `1:1` axle synchronization.
2. **2D Interactive Physics Simulator:** Open `gravity_car_simulation.html` in any web browser to adjust hanging mass, car mass, $\mu_k$, $\mu_r$, winding radius, drop height, and tower spacing with live telemetry and force vectors.

## Limitations & Future Work

- **Experimental Benchmarking:** Replace hand-pull tests with a compact dense `1.00 kg` mass, directly weigh the car and measure $r$ with a vernier calliper, and record a fixed-camera run next to a tape measure.
- **Model Refinements:** Incorporate bearing friction, rotational inertia of the tyres/axles/flywheel, string layer radius variation, and taller towers to extend the `4.56 s` powered phase.

## License

Shared for educational and engineering portfolio purposes under the MIT License.
