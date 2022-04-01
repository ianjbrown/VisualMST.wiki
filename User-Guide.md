This is the user guide for VisualMST.

## Home Page

This is where you will first arrive in the application. This page features a brief description of the app as well as a call to action inviting you to other web pages.

![home](https://user-images.githubusercontent.com/59973876/161272970-dbe0d5a7-58ce-4c0f-bf4a-b17980897540.png)

## About Page

This is where you can find some background information about the app, minimum spanning trees and the algorithms featured.

![about](https://user-images.githubusercontent.com/59973876/161273260-bd646ad2-16ff-4dc9-bf2f-5c87ac3af4da.png)

## Contact Page

This is where you can find a link to the briefing sheet for the user evaluation, which in turn contains a link to the evaluation survey itself. Also included in this page is a short embedded form for you to leave a comment.

![contact](https://user-images.githubusercontent.com/59973876/161273387-3cd2ad07-b480-4679-aef4-488d441df76a.png)

## Algorithms Page

The algorithms page features a tabs component where you can select between Kruskal's or Prim's algorithm. Once you have made your choice, fill in the short form selecting the number of vertices should be in the graph and whether you would like to generate a pre-determined graph or import your own.

### Generate Pre-determined Graph.

If you select this option, theres nothing else to do but submit the form and the app will advance to the visualisation page.

![generate](https://user-images.githubusercontent.com/59973876/161273437-8fedf358-378a-49c9-b3e0-964e94aceb0f.png)

### Import Graph

If you select this option, an additional field will appear for you to attach a graph file representing the adjacency list of a graph instance.

![import](https://user-images.githubusercontent.com/59973876/161273743-7f92f868-6108-44a2-8233-1df8d2705635.png)

Here is an example of such a file.

![file](https://user-images.githubusercontent.com/59973876/161274177-b8649827-e54f-477f-8c8e-17f7bf17e626.png)

In this file, each line denotes an edge in the graph with the first two numbers indicating the vertices connected and the third number representing the edge weight between them. Once you have attached the graph file you can submit the form to advance to the visualisation page.

## Algorithm Visualisation Page

After submitting the form you should be taken to the algorithm visualisation page.

![vispageannotated](https://user-images.githubusercontent.com/59973876/161275808-db239809-f075-4a43-9b39-38bdebe6ca8d.png)

The image is annotated to describe the features as follows:

### A - Algorithm Name

### B - Current Step Message

### C - Canvas containing the graph visualisation

### D - Close button to return to home page

### E - Arrow to toggle the info panel in/out of view

### F - Live Pseudocode, the currently active line is highlighted

### G - Representation of the edges queue in the algorithm at that moment

### H - Speed slider to adjust the speed of playback

### I - Playback buttons, from left:
* First Step
* Previous Step
* Play/Pause
* Next Step
* Last Step

### J - Toggle to hide the original graph, isolating the minimum spanning tree to allow a closer inspection.




