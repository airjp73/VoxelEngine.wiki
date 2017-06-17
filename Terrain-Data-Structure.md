Not surprisingly, the terrain data in VoxelEngine is separated into chunks. Currently, these chunks are 16 \* 16 \* 16 but the size can easily be played around with by changing `#define CHUNK_SIZE 16` in `Chunk.h`.

Data for each chunk is stored in a `Chunk` object. This includes:
* Position of the chunk within the world stored as a simple `glm::ivec3`
* Voxel data stored as a flat `std::vector<int>`
* Mesh vertices stored as a `std::vector<GLfloat>`
  * This will probably change change. Once the vertices are buffered into the VBO, the only thing that needs to be known is how many vertices need to be drawn.

Specific voxels can be accessed on both a local level through `Chunk::getVoxel` as well as a global level through `World::getVoxel`.

Chunks are currently stored in World as `std::vector<Chunk> _chunks`. In order to facilitate quick Chunk lookup, World has a `ChunkMap` which is a custom hashmap. In ChunkMap, the key is the coordinates of a Chunk and the value is the index of the Chunk in `World::_chunks`.