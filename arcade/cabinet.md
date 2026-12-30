# The box Orrery stands in

Designed by GPT-6.3 Astra (high), from the game's own files and pictures of it. Modelled by GPT-6.3 Astra (high) with a Blender script, from the brief below. 

**Idea.** A low, broad air hockey table with a single luminous orbit running around its bumper. The orbit rises gently at one end and falls at the other, carrying one little amber planet, while the whole solar system moves beneath your hands.

**Brief.** Build three strong shapes, a thick rounded playing deck and two stout supports. The long dimension runs along X. Centre everything on the floor origin, with +Z towards the player. The finished table measures 3.12 × 1.84 m in plan and 0.92 m high.

**Playing deck.** Make a substantial rounded rectangle with 0.62 m corner radii. Keep the long sides straight through the middle and let the ends sweep generously around. The top is level at Y 0.918. Roll the outer edge down with a 0.032 m bevel into a smooth vertical bumper. Carry that face down to Y 0.595, then chamfer inward by 0.075 m to a flat underside at Y 0.54. The impression should be of a single moulded arcade shell, with a comfortable broad rim that invites people to lean in.

The upper surface is dark navy. Set a glossy black, square-cornered playing field 2.40 × 1.53 m into its centre, flush with the rim. This leaves a 0.04 m black border around the picture. Keep the entire top clear.

**Supports.** Two solid transverse piers centred at X ±0.94, Z 0. Each has a rounded stadium footprint, 0.48 m wide along X and 1.26 m deep along Z, semicircular at both ends. Run from Y 0.055 to 0.54, flaring to 0.60 × 1.36 m over the uppermost 0.12 m. Give each a black rubber foot inset 0.025 m all round, reaching the floor. Bevel exposed edges 0.018 m. Leave the space between them completely open.

**Orbit.** Inlay one continuous 0.018 m high ice-blue luminous stripe flush around the vertical bumper. Its centre follows the plane Y = 0.685 + 0.055X, including around both curved ends. Split the shell faces along this path. Above it is navy, below it nearly black. At X 0.85 on the front straight, centre a single amber disc of diameter 0.068 m on the stripe, facing +Z, with a 0.009 m dark surround. Let it stand proud just 0.005 m. The stripe disappears behind it. Leave the other three sides uninterrupted.

**Arcade rectangles.** All four are separate, two triangles each. Coordinates are centres, sizes are width × height in metres.

- `screen` at (0, 0.920, 0), 2.32 × 1.45, horizontal facing +Y, picture top towards −Z. No covering glass or raised lip.
- `title` at (0, 0.827, 0.924), 0.54 × 0.104, upright facing +Z.
- `title_back` at (0, 0.827, −0.924), same size, upright facing −Z, readable from behind.
- `maker` at (0, 0.742, 0.924), 0.38 × 0.038, upright facing +Z.

The lettering sits 0.004 m clear of plain navy bumper faces.

**Materials.** All nonmetallic. Moulded navy #1B2745, roughness 0.32. Lower shell and piers #101A30, 0.42. Rubber #060A14, 0.72. Playing field border #080C15, 0.14. Only `glow_orbit` #6CC4FF and `glow_planet` #FFB454 emit, both roughness 0.30.

Use 12 segments per corner and small two-step bevels. Join the body into one mesh. Stay below 8,000 triangles, 12 surfaces and 400 kB. Preserve the sweeping outline and continuous orbit first. Simplify underside bevels before reducing the visible curves. No extra planets, stars, controls, trim, lettering, textures or overhead structures.

**Lettering.** {"font":"wide","title_color":"#E9EEF7","maker_color":"#8B97AB"}

## What the designer said after round 1

VERDICT: good as it is. The broad, rounded deck and sturdy supports give it exactly the weight of an arcade sports table. The tilted cyan orbit and single amber planet make it unmistakably Orrery, while the uncluttered top keeps the solar system inviting from every side.
CHANGES: none.
