<<<<<<< HEAD
# Black_hole_simulator

cat > README.md <<'EOF'
# Black Hole Simulator

A C++ OpenGL project demonstrating gravitational lensing and a black hole ray-tracing simulation.

## How to build (Ubuntu / Debian)
1. Install dependencies:
   ```bash
   sudo apt update
   sudo apt install -y build-essential cmake git libglew-dev libglfw3-dev libglm-dev libgl1-mesa-dev
   
2. Build:

mkdir -p build && cd build
cmake -S .. -B .
cmake --build . -- -j$(nproc)

3. Run the demo (example):

./black_hole   # or ./2D_lensing (check build/ for actual binary name)


---

# 3 — Initialize git (if you removed `.git` earlier) and commit
If you already ran `git init` and committed, skip `git init`. If not, run:

```bash
# initialize (if needed)
git init

# stage all files
git add .

# commit
git commit -m "Initial commit: Black Hole Simulator - C++ OpenGL project"
=======
# black_hole
Black hole simulation project
Here is the black hole raw code, everything will be inside a src bin incase you want to copy the files
I'm writing this as I'm beginning this project (hopefully I complete it ;D) here is what I plan to do:

1. Ray-tracing : add ray tracing to the gravity simulation to simulate gravitational lensing
2. Accretion disk : simulate accreciate disk using the ray tracing + the halos
3. Spacetime curvature : demonstrate visually the "trapdoor in spacetime" that is black holes using spacetime grid
4. [optional] try to make it run realtime ;D

I hope it works :/
