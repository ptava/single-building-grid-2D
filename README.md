Example of grid generation for 2D test cases.

```bash
# Generate background grid
blockMesh

# Add building block
surfaceFeatureExtract
snappyHexMesh

# Get the 2D slice with the building
snappyHexMesh
transformPoints
extrudeMesh
```

