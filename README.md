# QuadTree

A comparative study of image histogram computation using classic 2D arrays versus a QuadTree data structure.

## Background

Computing a histogram over an entire image is straightforward with a flat 2D array — iterate over every pixel, bucket its intensity, and you are done in **O(N)** where N is the total number of pixels.

The story changes when you need the histogram of an **arbitrary rectangular region** of the image. With a plain 2D array you must scan every pixel inside that region, giving **O(W x H)** per query where W and H are the width and height of the region. There is no way to skip work even if large portions of the region share the same intensity distribution.

## Why a QuadTree

A QuadTree recursively partitions the image into four quadrants. Each node can store a **precomputed partial histogram** for the area it covers. This unlocks two key advantages when querying sub-regions:

1. **Early pruning** — If a query region fully contains a node's bounding box, the node's precomputed histogram can be merged directly into the result without visiting any of its children. Large uniform areas are resolved in constant time per node.

2. **Selective descent** — The tree only recurses into children whose bounding boxes intersect the query region, skipping entire quadrants that fall outside it.

For a balanced tree of depth **d**, a region query touches at most **O(d)** levels and up to **O(d x P)** nodes along the perimeter of the query rectangle (where P is the perimeter in node-widths), compared to visiting every enclosed pixel in the 2D-array approach.

### When the QuadTree wins

| Scenario | 2D Array | QuadTree |
|---|---|---|
| Full-image histogram | O(N) | O(N) — no advantage |
| Small sub-region histogram | O(W x H) | O(d) to O(d x P) |
| Many repeated sub-region queries | O(W x H) each | Precomputed nodes amortise cost |
| Sparse / non-uniform images | No benefit from sparsity | Adaptive depth skips uniform regions |

In short, the QuadTree trades a one-time build cost for **dramatically faster partial-region histogram queries**, making it the better choice whenever you need histograms over many or arbitrary portions of an image.

## Project Structure

| File | Description |
|---|---|
| `Constructs.h/cpp` | Primitive types (`Point2i`, `Vec2f`) and their arithmetic operators |
| `QuadTreeOccupant.h/cpp` | `AABB` (axis-aligned bounding box) and `QuadTreeOccupant` base class |
| `QuadTreeNode.h/cpp` | Internal tree node — partitioning, merging, and region queries |
| `QuadTree.h/cpp` | Top-level tree interface for insertion, clearing, and querying |

## Building

The project is standard C++ with no external dependencies. Compile with any C++11-compatible compiler:

```bash
g++ -std=c++11 -O2 Constructs.cpp QuadTreeOccupant.cpp QuadTreeNode.cpp QuadTree.cpp -o quadtree
```
