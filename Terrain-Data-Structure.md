Not surprisingly, the terrain data in VoxelEngine is separated into chunks. Currently, these chunks are 16 \* 16 \* 16 but the size can easily be played around with by changing `#define CHUNK_SIZE 16` in `Chunk.h`.

Data for each chunk is stored in a `Chunk` object. This includes:
* Position of the chunk within the world stored as a simple `glm::ivec3`
* Voxel data stored as a flat `std::vector<int>`
* Mesh vertices stored as a `std::vector<GLfloat>`

Specific voxels can be accessed on both a local level through `Chunk::getVoxel` as well as a global level through `World::getVoxel`.

Chunks are currently stored in the world as a `std::vector<Chunk>`. This will require looping through every chunk in order to find specific chunks. Down the road as the engine becomes more and more fleshed out, it may become necessary to switch to a more flexible data structure.