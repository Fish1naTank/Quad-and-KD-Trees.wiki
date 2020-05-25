<p><strong>Brief Description:</strong></p>
<p>Spatial partitioning is the prosses of dividing a space into two or more disjoint subsets.</p>
<p>The goal of which is to efficiently locate objects by storing them in a data structure organized by their positions (Nystrom, R. (2014)).</p>
<p>Some common space-partitioning systems include: BSP trees, Quadtrees, Octrees, k-d trees, Bounding volume hierarchies and much more.</p>
<p>For this tool I chose to focus on a 2D space using a Quad and k-d tree.</p>
<p><strong>Pertaining to Trees:</strong></p>
<p>trees can be used to organize all kinds of information. In this application I organize 2D shapes.</p>
<p>Quick definitions:</p>
<p>Capacity: The amount of points permitted in a space before the tree will subdivide.</p>
<p>Quadtree: most often used to partition a two-dimensional space by recursively subdividing it into four quadrants.</p>
<p>k-d tree: The k-d tree is a binary tree with each recursive split dividing the space into two parts along an axis. The tree will continue to subdivide cycling through each axis until the amount of points in each subdivided space is less than or equal to the capacity.</p>
<p>In a 2D example a split on the x axis will place all points with position x less than the split into the left subtree, and all points with position x larger than the split into the right subtree.</p>
<p><strong>More about this tool:</strong></p>
<p>This tool was created to test the efficiency of different trees in various object conditions, as well as a fun way to play with different spatial partitioning methods</p>
<p>The user can</p>
<p>Draw points, switch between two draw modes (Draw point, draw cloud).</p>
<p>switch between 3 tree modes (no tree, Quadtree, k-d tree).</p>
<p>view the tree drawn on screen and control the tree capacity.</p>
<p>Toggle varying point size and switch shape type.</p>
<p>Toggle moving points, window boundary, and object collision.</p>
<p>Toggle a possible point mode highlighting the objects that the mouse box is calculating collisions for.</p>
<p>list of controls in the readme</p>
<p>What is it based on?</p>
<p>The tool was built using visual studio and SFML in C#.</p>
<p>Here is a list of resources I used:</p>
<p>SFML: <a href="https://www.sfml-dev.org/download/bindings.php">https://www.sfml-dev.org/download/bindings.php</a></p>
<p>YouTube tutorials:</p>
<p>The Coding Train. (2018, Mar 26). Coding Challenge #98.1: Quadtree - Part 1 [Video]. YouTube. <a href="https://www.youtube.com/watch?v=OJxEcs0w_kE&amp;list=LL0gU3dR5tdoOUlIaEB84rHA&amp;index=8&amp;t=0s">https://www.youtube.com/watch?v=OJxEcs0w_kE&amp;list=LL0gU3dR5tdoOUlIaEB84rHA&amp;index=8&amp;t=0s</a></p>
<p>Lucky Goodrich. (2017, Feb 7). C# Game Tutorial | Intermediate / Beginner | SFML | Chapter 1: Gameloop [1/4] [Video]. YouTube. <a href="https://www.youtube.com/watch?v=rcNlR_Loz0g&amp;list=LL0gU3dR5tdoOUlIaEB84rHA&amp;index=12&amp;t=0s">https://www.youtube.com/watch?v=rcNlR_Loz0g&amp;list=LL0gU3dR5tdoOUlIaEB84rHA&amp;index=12&amp;t=0s</a></p>
<p>&nbsp;</p>
<p><strong>Evaluation Proposal: </strong>Implement in 2D Quad and KD Trees and compare the construction plus evaluation times in different object conditions.</p>
<p>&nbsp;</p>
<p><strong>Relevance:</strong></p>
<p>Spatial partitioning is advantageous when keeping track of a large number of non-static objects. It is often used when a &ldquo;game engine often needs to answer to the question, &lsquo;What objects are near this location?&rsquo; If it has to answer this enough times each frame, it can start to be a performance bottleneck&rdquo; (Nystrom, R. (2014)). This is especially evident when more calculations are required to calculate collisions or in the case of computer graphics raytracing.</p>
<p>Nystrom, R. (2014). Spatial Partition. In Game Programming Patterns. Genever Benning. Retrieved from <a href="https://gameprogrammingpatterns.com/spatial-partition.html">https://gameprogrammingpatterns.com/spatial-partition.html</a></p>
<p>Tunnel, R., Jaggo, J., &amp; Luik, M. (n.d.). Ray Tracing, Space Partitioning, BVH. Retrieved from <a href="https://cglearn.codelight.eu/pub/computer-graphics">https://cglearn.codelight.eu/pub/computer-graphics</a></p>
<p>&nbsp;</p>
<p><strong>Comparing Quad and KD Trees Collision Test:</strong></p>
<p><img src="http://nicolasfish.nl/wp-content/uploads/2020/05/Collision-Test-Image.png" alt="" width="582" height="298" /></p>
<p>The average FPS of a no tree base case, a Quad, and KD tree with object counts ranging from 100 to 1600 objects running circle collision checks. The trees also have a capacity of 1.</p>
<p><strong>Analysis:</strong></p>
<p>A quick look at the graph and the Quadtree is clearly our winner dramatically increasing the average fps. The KD tree on the other hand though there is a clear boost it is not large enough to truly make a difference. Both trees where drawn with a capacity of 1, though this is not the most efficient way to divide our points it doses clearly show the cost of splitting the screen for each point. This helps us best compare with the next test.</p>
<p>&nbsp;</p>
<p><strong>Comparing Quad and KD Trees Capacity Test 1000:</strong></p>
<p><img src="http://nicolasfish.nl/wp-content/uploads/2020/05/Capacity-Test-1000-Image.png" alt="" width="582" height="297" /></p>
<p>Average FPS of a no tree base case, a Quad, and KD tree with an object count of 1000 running circle collision checks. The tests run the trees with capacity ranging from 1 to 20.</p>
<p><strong>Analysis:</strong></p>
<p>With 1000 points increasing the quad tree capacity to its most efficient brings the average fps up to 50. This then plateaus with less impact as the tree splits less and less as the capacity increases. It is difficult to see if this changes the KD tree at all so let&rsquo;s do one more test with less points.</p>
<p>&nbsp;</p>
<p><strong>Comparing Quad and KD Trees Capacity Test 500:</strong></p>
<p>&nbsp;<img src="http://nicolasfish.nl/wp-content/uploads/2020/05/Capacity-Test-500-Image.png" alt="" width="582" height="598" /></p>
<p>Average FPS of a no tree base case, a Quad, and KD tree with an object count of 500 running circle collision checks. The tests run the trees with capacity ranging from 1 to 20.</p>
<p><strong>Analysis:</strong></p>
<p>The first thing that stands out is the different optimal capacity for quad tree then from 1000 points but otherwise we see a similar trend for the Quadtree. I removed the quad tree from the last graph for a closer look at the KD tree. Again we see that an increase in capacity helps and plateaus near 40 fps almost doubling the initial base case.</p>
<p><strong>Aftermath:</strong></p>
<p>With out a doubt implementing a special partitioning algorithm can have a drastic effect on the fps and is essential when hitting higher object counts. We also see that there is an optimal capacity when generating these trees and it may be interesting to look into how we can find it.</p>
<p>Moving forward I would like to spend more time on looking at ways to optimize the k-d tree in this environment through different sorting methods. I would also like to experiment with a few other partitioning algorithms.</p>