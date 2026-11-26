# voronoi_visualizer

# Voronoi & Delaunay Visualizer

An interactive 2D visualizer for Voronoi diagrams and Delaunay triangulations. It's a single HTML file with no dependencies, no build step and no backend. Place points, segments and polygons, drag them around, and watch both structures update live.

## Features

- **Shapes:** points, line segments and polygons
- **Tools:** Point, Segment, Polygon, Move, Undo, Clear
- **Live editing:** drag any point, endpoint or vertex and everything recomputes
- **Display toggles:** Voronoi cells, Delaunay triangulation, circumcircles and sites
- **Duality view:** Delaunay edges are drawn over the Voronoi cells
- **Hover:** hover over a triangle to see its circumcircle and center
- **Random mode:** generate 3 to 100 random points with a slider
- **Export:** save the canvas as a PNG
- **Responsive:** works with mouse and touch, and follows light and dark mode

## Usage

1. Open `index.html` in any modern browser.
2. Pick a tool and click on the canvas.
   - **Point:** click once.
   - **Segment:** click both ends.
   - **Polygon:** click each vertex, then click the first vertex or double-click to close it.
3. Switch to **Move** and drag vertices.
4. Use the toggles to show or hide Voronoi, Delaunay, circumcircles and sites.

## How it works

- **Voronoi diagram:** every shape is split into sites. Points and vertices are point sites, and the open interior of each segment or polygon edge is a separate site. Each pixel (3 px cells) is colored by its nearest site, and borders are drawn where the nearest site changes. This is a raster approximation, not an exact vector diagram.
- **Delaunay triangulation:** the Bowyer-Watson algorithm, run on all vertex points (points, segment endpoints and polygon vertices). Each triangle's circumcircle contains no other point.
- **Relation:** each Voronoi vertex is the circumcenter of a Delaunay triangle, and each Delaunay edge is perpendicular to the Voronoi edge it crosses.

## Limitations

- The Voronoi map is rasterized, so edges are accurate to about a pixel.
- The Delaunay triangulation uses points only. It is not a segment Delaunay graph, so it won't match the Voronoi diagram exactly when segments are present.
- Bowyer-Watson here is O(n²), which is fine for hundreds of points but not thousands.


## Tech

Plain HTML, CSS and JavaScript with the Canvas 2D API.
