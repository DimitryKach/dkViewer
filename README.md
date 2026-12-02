# dkViewer

A small C++17 / OpenGL sandbox for physics and geometry experiments. Its main piece is an **implicit mass-spring cloth solver** with a hand-written sparse linear algebra library and conjugate gradient solver. I wrote these to replace an Eigen-based prototype, and in the current benchmark the custom solver is ~32x faster per step.

This is a personal project. The viewer is the scaffolding, and the solver and linear algebra code are the interesting parts.

![dkViewer: cloth simulation with wireframe overlay](viewer_demo.jpg "dkViewer cloth demo")

---

## Highlights

### Implicit cloth solver (`DKSpringSolver`)
- Mass-spring cloth (structural and shear springs) built from the edges of an arbitrary OBJ mesh.
- **Linearized implicit Euler** integration, following Baraff & Witkin. Each step assembles the force Jacobians `dF/dx` and `dF/dv` into a sparse system and solves for the velocity update `Δv`.
- Vertex/triangle collision detection against collider meshes.
- Stiffness, damping, mass, time step and collision tolerance are adjustable live from the ImGui panel.

### Custom linear algebra library (`include/LinAlgLib.h`)
A header-only templated library written for this solver:
- `Vec`, `Matrix` (dense), `SparseMatrix` (CSR, with construction from triplets), plus stack-allocated `Vec3` / `Matrix3` for per-spring math.
- `SolveCG`, a conjugate gradient solver for the SPD system from the implicit step.
- In-place operations (`addScaled`, `+=`, `*=`, `mul(x, out)`) so the inner loops don't allocate.

### Performance work
I tracked the speed against the Eigen version (`EigenSpringSolver`) one commit at a time:
1. Replaced the Eigen sparse direct solve (`SparseLU`) with the custom CSR matrix and CG solver.
2. Removed temporary allocations and copies in the hot loops by switching to in-place operations.
3. **Cached the sparse indices.** The sparsity pattern is fixed, so each spring's Jacobian blocks are written directly into the CSR value array through precomputed indices instead of rebuilding the matrix every step.
4. Used stack-allocated `Vec3` / `Matrix3` for per-spring computations instead of heap-backed vectors.
5. Wrote the dense kernels to be easy to vectorize (IKJ loop order, `__restrict` pointers) and compiled them with AVX2 enabled (`/arch:AVX2 /fp:fast` on MSVC).

### Other bits
- Linear octree acceleration structure (single subdivision level, work in progress).
- AABB, OBJ loading (tinyobjloader / Assimp), texture manager, camera, wireframe geometry shader.
- A start on a full Baraff–Witkin cloth model (`BWClothSolver`, work in progress).

---

## Project layout

```
include/   headers (LinAlgLib.h, solvers, mesh, scene, camera, ...)
src/       core library (dkViewerCore) + main.cpp (viewer executable)
tests/     GoogleTest unit tests and the speed benchmark
assets/    shaders, OBJ models, textures
```

## Building

The project uses CMake (3.19+), and FetchContent pulls in its dependencies: GLFW, GLAD, Dear ImGui (docking), Assimp, GoogleTest, and Eigen if it isn't already installed. OpenMP is required.

It's currently developed on **Windows with Visual Studio 2022**, and presets are included:

```bash
cmake --preset vs2022-release
cmake --build --preset vs2022-release
```

The AVX2 / fast-math flags are only set for MSVC right now. Other compilers will build it without them.

## Tests

```bash
ctest --preset vs2022-release        # or run the executables directly
```

- `dkViewerTests`: mesh loading, octree, and linear algebra (vectors, dense/sparse matrices, triplet construction, CG solves).
- `SpringTests`: spring setup.
- `SpeedTests`: a standalone benchmark comparing the Eigen and custom cloth solvers, plus dense matrix multiply variants.

## Write-up

I wrote a longer case study of the optimization work on LinkedIn: [How I stopped worrying about pixels and learned to love SIMD](https://www.linkedin.com/pulse/how-i-stopped-worrying-pixels-learned-love-simd-dimitry-kachkovski-zi6pf/)

## Roadmap

- Finish the Baraff–Witkin cloth model (stretch, shear, bend conditions).
- Use the octree for collision broad-phase.
- Preconditioned CG.
- Cross-platform compiler flags (GCC/Clang).