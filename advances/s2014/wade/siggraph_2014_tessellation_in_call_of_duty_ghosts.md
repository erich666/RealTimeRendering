Tessellation in Call of Duty: Ghosts
====================================

*Don't forget to start IWRemote*
*Don't forget to get the thanks slide up in Chrome*

Hi my name is Wade Brainerd and I work for Activision.  I'll be speaking today about Tessellation in Call of Duty: Ghosts.

*Break*

Call of Duty: Ghosts was released last fall, and was a launch title for the Xbox One and Playstation 4.

We used tessellation in two different parts of our graphics pipeline: On models, Catmull Clark Subdivision Surfaces, and on terrain, Displacement maps.

Catmull Clark Subdivision Surfaces
==================================

# Definition

Catmull Clark Subdivision Surfaces, or SubDs for short, were invented by Ed Catmull and Jim Clark and published in 1978.  They say all the important graphics advances happened in the 70s, and this is no exception.  I was about 6 months old at the time.  

*Break*

Subdivision surfaces are popular in the film industry for their ease of authoring and low memory cost.  Many of Pixar's characters and props are modeled as subdivision surfaces.

A subdivision surface is defined by a control mesh.  The control mesh can have faces with any number of vertices, though quads are the most natural.  Only vertex positions and topology contribute to the final surface.

*Break*

One way to make a subdivision surface is to select an object in Maya and press the number 2 on your keyboard.  Whatever you have selected will be smoothed using Maya's version of the SubD rules.  

*Break*

You may then edit the control mesh and watch Maya's viewport interactively update the result. 

We implemented SubDs on Ghosts at the request of our art lead, Jake Rowell, who has a background in film.  We agreed up front that our pipeline would be based around Maya, that our implementation should match theirs as closely as possible.

*Break and turn*

# Recursive algorithm

To evaluate a SubD, you repeatedly apply a series of simple rules to the control mesh. This is called global subdivision.  

First, you insert a new vertex at the center of each face, called a face point.This point is the average of the vertices of the face.  

Then you insert one vertex along each edge, weighted by the edge's vertex endpoints and neighboring face points; these are called edge points.  

Last, you move the original vertices toward their adjacent edge endpoints and face point neighbors.  These are now called vertex points.  

Once all the new vertices have been created, they are stitched together as quads, starting with the face points and walking around the connected edges

It's interesting to note that after the first global subdivision step, all faces become quads, regardless of the input, though these quads are not generally planar.

We can now treat the result as a new control mesh, and repeat the subdivision. 

As we continue to subdivide, the resultant mesh gets closer to the subdivision surface, which we also call the limit surface.

If the control mesh is not closed, rules are slightly different at border edges.  Border edge points are just the midpoint of the edge, and border vertex points are moved only towards their border edge endpoints, not towards inner edge endpoints or face points.

When topological circumstances get weird, like in non-manifold geometry, vertex points become corner vertex points and are not moved at all.

# Implementation

It's fine to run global subdivision offline, and send the results through a standard model pipeline.  But global subdivision can also be implemented efficiently on modern GPUs in realtime, assuming the topology is fixed.  

First, analyze the control mesh and create a table of input vertex indices and weights, according to the Catmull Clark rules. 

By executing a sequence of  compute shader passes over the vertex buffer, we calculate the face points, edge points and vertex points.  These points are then used to render the model, along with a prebuilt triangle index buffer.

Why do this at runtime?  One reason is that you can skin the control mesh, and then use compute shaders to evaluate the final mesh for rendering.  The control mesh is much cheaper to skin, and this enables more expensive techniques like dual quaternion, tension mapping, up to 8 bones, and blend shapes.

# Quad edge mesh

To build the tables, we require a data structure which represents the topology of the mesh.  A good one to start with is the quad edge mesh, which uses directed half-edges to represent all elements of the mesh, including faces, vertices and edges.  This diagram shows how a half edge is connected to its various neighboring components.  

On the left we have a half edge running from origin vertex v0 to v1.  It stores its vertex indices, and the face it's connected to.  Crucially, it also stores connections to other half edges.  

We have the next half edge on the same face, winding clockwise, called Fnext, and the previous half edge on the same face, winding counterclockise, called Fprev.  

We also have the next half edge departing from the origin vertex, winding clockwise, called Vnext, and the previous half edge departing from the origin vertex, winding counter clockwise, called Vprev. t Finally, we store a reference to the corresponding edge going in the opposite direction, called Eopposite, if this is not a border edge.

This slide backs up the diagram with an example of how the half edge might be defined in C.

I've created an example implementation of the Quad Edge Mesh and global subdivision in JavaScript / WebGL, which you're welcome to use as a starting point.

*break*

This room contains some examples of game models rendered using compute shader global subdivision.

# B-spline algorithm

When a face in the control mesh is a quad, surrounded by eight other quads in the topology, its limit surface can be evaluated directly as a B-spline surface, without resorting to global subdivision.  

The faces surrounding a face in the control mesh topology are called its "one ring" faces.  

To qualify for B-spline evaluation, note that all four vertices of the face must connect to exactly four edges.

By treating the vertices of the face and its one ring neighbors as a 4x4 grid, we have the coefficients for a bicubic function which evaluates to the limit surface.  

These 16 points are stored in an index buffer, the control mesh vertices are stored in a vertex buffer, and together they are passed through the tessellation pipeline.

Faces which meet the criteria for B-spline surfaces are called "regular faces" or "regular patches".  Faces which do not meet this criteria are called "irregular faces" or "irregular patches".  Vertices which are connected to other than four edges are called "extraordinary vertices".

*Matthias says you can transform a pentagon into a regular patch*
*Subdividing once, it becomes regular*

Some examples of faces which do not meet the regular criteria include faces connected to extraordinary vertices, *next slide*, faces whose one ring faces are not quads, and border faces.

Let's look at how global subdivision affects regular patch extraction.

With each level of global subdivision, the result is a new control mesh, on its way to the limit surface.  As we subdivide, more faces will meet the criteria and become regular.  The light patches here are regular, while the dark shaded patches are still connected to an extraordinary vertex.

With a cube, the second subdivision introduces regular faces, and you can start to see the isolation of the extraordinary vertices.

I've highlighted regular one face and its corresponding control points so you can see exactly what runs through the bspline function.

Eventually, only tiny clusters of irregular faces are left around borders and extraordinary vertices.  Unfortunately, no amount of global subdivision will eliminate the irregular faces entirely.

# Feature Adaptive

This is where feature adaptive subdivision comes into play.  Invented by Matthias Niessner, Charles Loop, Mark Meyer, and Tony Derose, Feature Adaptive subdivision divides the faces into regular and irregular lists, evaluating regular faces with the tessellation hardware and irregular faces with global subdivision.  At each global subdivision level, regular faces are extracted, leaving only the irregular ones to subdivide globally.

Neissner's paper shows significant memory and performance benefits for feature adaptive subdivision compared with global subdivision, and as the algorithm is a superset of global subdivision, we had a good fallback option in case tessellation failed to work out.  So, feature adaptive subdivision is what we decided to implement.

About halfway through our implementation, Pixar released OpenSubdiv,  an open source library that implements feature adaptive subdivision, among other algorithms.  This would be a good starting point for anyone who is looking to do their own implementation.  

Maya 2015 even includes OpenSubdiv as a standard feature in the viewport renderer.

Neissner's own source code is also available from Microsoft Research, and is another good starting point.

# Implementation steps

We started by implementing global subdivision only in our model pipeline, so the artists were able to try modeling SubDs quickly and give feedback.  The model exporter was upgraded to export N-sided faces, and the model converter ran global subdivision and produced a triangle mesh.

*Change U of Tokyo*

The next stage in our implementation was to move the subdivision out of the model converter and into the runtime, using compute shaders to perform the global subdivision, driven by tables emitted by the model converter.

The first version of table generation was written by one of our summer interns, Maceij Kot, from the Tokyo Institute of Technoloy.

Once runtime global subdivision was working well, we moved on to extracting regular patches from our control mesh topology and using hardware tessellation to render them.  

The initial tessellation work was done by our other intern, Kefei Lei, from Brown University.

# Second demo scene

The models in this scene are rendered using feature adaptive subdivision.  Blue, yellow and purple wireframe represent regular faces, thus tessellation, while red continues to represent irregular faces, thus global subdivision.

Now I'll talk about the changes we've made to feature adaptive subdivision to best fit it into our content pipeline.

# Cracks

The first such detail is crack resolution.

The first source of cracks I want to talk about is tessellation factors differing between the regular and irregular faces.  

Global subdivision can only divide faces evenly, but the tessellator should divide things as much as it wants to.  With a different number of divisions along each side of the edge, cracks appear.  

To solve this, we store flags alongside each regular face, with a bit for each edge to indicate whether that edge connects to an irregular face.  If the bit is set, we lock the tessellation factor for that edge to the global subdivision level for the model. 

This resolves one source of cracks, but as you can see the mesh is not closed.

The next source of cracks is the limit surface itself.  

Recall from the description of global subdivision, as you repeat the process, the vertices approach the limit surface.  The B-spline function used by the tessellator outputs vertices that are on the limit surface.  

To resolve this discrepancy, we identify the global subdivision vertices that are coincident with tessellated vertices.  We call these transition points, and run the B-spline evaluation code in the compute shader, using the corresponding regular patch and domain location as inputs.  We write the result to the vertex buffer, instead of the global subdivision result.

This diagram shows the border between regular and irregular faces, and the transition points and edge point flags.

# Texture coordinate smoothing

The next detail I want to talk about is texture coordinate smoothing.

When SubD smooths the surface of the control mesh, it pulls the existing vertices towards their neighbors.  Depending on the shape and size of the polygons, this can move vertices quite far.  If vertex components like texture coordinates are linearly interpolated, they suffer from stretching.

The solution is to apply the SubD algorithm to the texture coordinates also, which, assuming they were mapped uniformly to begin with, applies something like the inverse of the stretching of the vertex positions.  This is something that Maya's implementation does automatically.  

The Catmull Clark rules depend on topology, and UV topology can be different from vertex topology.  While vertex borders can always be considered UV borders, UV borders often exist where vertices are smooth.

*Could really use a slide here*

We encode the UV topology as a subset of the vertex topology.  At UV borders, vertices are duplicated, as with a triangle mesh.  The SubD tables reflect which influences are for vertices only, and which influences are also for UVs.

Mention Bat's grenade rationale?

# Vertex splitting

The next detail I'd like to talk about is vertex splitting.

In Maya, artists can arbitrarily split and merge coincident vertices, and this affects the topology that SubD uses to smooth the mesh.

Artists can take advantage of this in SubD models to create sharp creases, by intentionally splitting the vertices along the crease.  Similarly, UVs can be split or merged to affect the UV smoothing topology.

The top ring of this pulley was modeled using intentionally split vertices to create a sharp crease.  Our artists call this the split edge technique.  If the vertices were not split, the ring would look like this.

*Button*

If the game engine is going to match Maya, vertices and UVs cannot be reindexed by the content pipeline until after the topology is analyzed.

# Adaptive tessellation

The principal advantage of using tessellation hardware instead of offline tessellation is the ability to adaptively change the tessellation amount as required.

The goal of adaptive tessellation is to emit the right number of vertices for each edge, such that the curvature of the model is well represented.  
    
Our approach is to evaluate the limit surface in screen space at discrete points around each patch.  These points include each corner, and midpoint of each edge, for 8 points total.

If the edge were not subdivided, the output geometry would be flat and the midpoint would lie on the line between the two limit surface corners.  

If the edge was subdivided once, the midpoint of the output geometry would lie exactly on the limit surface.  We use distance between these two points as our estimate of patch curvature, and derive the tessellation factor from it.

# Adaptive demo

These two cylinders are topologically equivalent, though one is straight and the other is curved.  Observe that when adaptive tessellation is disabled, the straight cylinder tessellates too much, while the curved cylinder does not tessellate enough.  With adaptive enabled, both cylinders tessellate the appropriate amount.

Our adaptive metric works well enough that we can use integer tessellation factors, which generate fewer triangles than fractional tessellation factors, and are a significant performance win.

In this weapon model, I can toggle adaptive subdivision on and off to show that the image quality is maintained, despite using drastically fewer vertices.
]]
# Extending patches

Our regular patches are fast and look great close up, but what about the irregular patches?  They require memory for the tables and are only capable of dividing to power of 2 divisions.  

In well built geometry much of the model will be regular, but this isn't something artists are used to dealing with.

Some danger areas:

When artists are modeling with split edges, borders will prevent patches from being regular, because border faces do not have eight neighbors.  

Intersections between different parts of the model often require pentagons and extraordinary vertices.  

When texture mapping comes into play, UV seams are effectively border edges, and cut swaths of irregularity into the geometry.  Observe the pilot's shoulders, where two UV borders meet up and force the faces to be irregular.

We alleviated some of these issues by elevating certain topological special cases into custom regular patches.  

We were inspired in this direction by Neissner's more recent work, which implements semi-sharp creases as regular patches.

To extend regular patches to handle more cases, the hull shader tweaks the control points based on flags derived from the topology, before passing the control points to the domain shader.

For border or UV border edges, we extrapolate the nonexistent control points linearly from the inner control points.  The resultant spline lies on the limit surface of the border edge.

For corner or UV corner vertices, we extrapolate edges as above, and extrapolate the missing corner vertex using other control points from the patch.

These extensions complicate the hull shader slightly, but we've greatly increased the amount of geometry that can run through the better looking, more efficient part of the pipeline.

This scene demonstates how patch extrapolation affects prop models.  The prop on the left has almost no regular patches, while the prop on the right is largely regular.  The purple edges on top and bottom of the canister are split edge borders.
t
# High level optimization

Now that we've described the pipeline, I'm going to switch over to performance.

We'll start with high level optimizations, and then move into lower level hardware specific analysis.

# Caching

The first high level optimization is pretty obvious.

Compute shader global subdivision runs very fast, but it's faster still to not run it.

For rigid models, we cache the subdivided irregular vertices.  This drops their compute time to 0, for some cost in memory.

# Culling

The next optimization relates to culling. 

If you set any of the tessfactors for a patch to 0, the patch is discarded.  The hardware still creates a domain shader wave, but it retires it nearly instantly, and there are no triangles.
    
For rigid models, we precalculate a normal cone for each patch, and use a simple dot product to backface cull patches at runtime.

I'm going to demonstrate the backface culling on this model by modifying the shader code to _only_ draw the backfaces, and live load it into the engine.

With normal cones, we can very efficiently identify backfacing patches and eliminate them.

Neissner, along with graduate student Jens Raab, actually helped to implement backface culling in our engine.

We also do view frustum culling, taking advantage of the fact that the convex hull of the 16 control points of a B-spline patch forms a bounding volume.

I'll demonstrate view frustum culling by modifying the shader to reduce the clip space viewport by 2/3rds.  Any patches which lie entirely outside the view frustum are discarded by the tessellation hardware.

The culling happens in the compute shader, and the result is stored in the dynamic packed tess factors buffer.  When the hull shader encounters a patch with the cull bit set, it sets the tessfactors to 0 and returns.

# Hull shader -> Compute shader

The next high level optimization was also suggested to us by Neissner.

The hull shader is divided into two parts- the control point function and the constants function.  The control point function runs one thread per cp, optionally altering its value.  The constants function runs one thread per patch, after the control point function has finished, and outputs the tessfactors, as well as any per-patch constants for the domain shader.  

Behind the scenes, these two shaders are actually compiled into one.  The combined shader runs the control point shader as one thread per control point, and then the first thread continues and runs the constants shader while the other threads go idle.

In our case, the most expensive calculation, evaluating 8 limit surface positions for curvature analysis, runs in the constants shader - on only 1 out of every 16 threads!

The solution is moving the calculation of tess factors from the hull shader stage into a compute shader.

*Slide*

We allocate a per-frame buffer to store the tess factors, packed down to 32bits per patch.  Each model instance is assigned an offset into this buffer. 

At the beginning of the frame we run the CS for each model, fetching the patches and doing the tess factor evaluation, then packing & storing the result to the buffer via a UAV.  

*Slide*

Moving the expensive calculation into a compute shader means that every thread runs a patch, giving full efficiency.  

When the hull shader runs, it only has to unpack the tess factors and pass them to the fixed function hardware.

Leaving the constants HS as a simple fetch / store also frees up hardware registers to run the DS and PS, meaning better parallelism for those expensive stages. 

In addition to giving better utilization, the tess factors can be reused for other passes. We use the same tess factors in the shadows, depth prepass and the lit pass.

# Dispatch serialization

On PC, a caveat to this optimization is dispatch serialization.  The CS dispatches are tiny, and we emit one per SubD surface in the scene.  

They all write to their own allocated segments of the packed tess factors buffer, but the driver doesn't know that, and it makes the dispatches run one at a time.  This makes our compute code run much slower on PCs than on consoles.

NVidia has a D3D 11 API extension which resolves this issue and we're working with the other vendors to get one added.

# Under-tessellation bottlenecks

The final high level optimization relates to under-tessellation.

*button*

Recall that with each step of global subdivision, additional regular patches appear in the topology, *button* but as these new patches are derived from previously subdivided faces, their hardware tessellation factors are lower. *button* *Green is last*

Due to the overhead of adding the Hull Shader and Domain Shader waves on top of the vertex shader waves, we found low tessellation factors to be a significant net performance loss.

To combat undertessellation, we chose to stop extracting regular patches after the base control mesh, and let the compute shaders take over.

# Low level analysis - Depth only

Now I'm going to switch from high level optimization to low level pipeline analysis.

For the purpose of low level analysis, I'll use depth only rendering as my case study.  Eliminating the pixel shader allows us to focus exclusively on the performance of the tessellation hardware and gain insight about its bottlenecks.  

# GCN bottleneck whack-a-mole

As Call of Duty: Ghosts launched on the new PS4 and XBoxOne game consoles, and these consoles are based on AMD's Graphics Core Next, we spent lots of time identifying and resolving bottlenecks specific to this architecture.

(I'm going to spare you the GCN architecture overview as hopefully everyone has had it burned into their mind by other talks.)

Sony has built an excellent tool for GCN performance analysis, called the Razor Thread Trace Viewer.  I'll be using screenshots from this tool to illustrate some of the bottlenecks.  

I'm very grateful to Sony for writing this tool and for allowing me to use these images to illustrate my points.

So, how much of the GPU does our tessellation pipeline utilize?  

# Initial utilization

Not much.  

Each GCN compute unit has 4 SIMDs, each of which can hold a maximum of 10 active waves, each of which runs 64 threads in parallel.  The SIMD holds multiple waves in order to hide latency by switching between them when there is a delay.

This image displays the timeline of waves running on the four SIMDs of one CU, in the depth only pass, with tessellation enabled, as visualized by the Razor Thread Trace Viewer.

At best we have one of each type of wave running simultaneously.  Yuck.  

The typical response here is "oh, tessellation, you're overwhelming the parameter cache".  But that's not the case, and even if it were, it's not the end of the story.

The thing I like about the Razor Thread Trace Viewer is that it's pretty good at giving you the ground truth.  

*slide*

On GCN, a hardware optimization called late parameter cache allocation allows vertex and domain shader waves to run up until the first export instruction, before waiting for space in the parameter cache.  When you're parameter cache bound, this typically shows up as a big empty gap right after the first green export tick.

But most of our waves were missing these gaps, so we're not likely parameter cache bound.

# VGPR & LDS utilization -> assembly

The number of waves which may be held by a SIMD is most often gated by the vector register, or VGPR count.  Our HLSL vertex, hull shader and domain shader use 8, 24 and 60 VGPRs respectively.  This left us gated on the domain shader, at 4 waves per SIMD.

By rewriting these three stages in GCN ISA assembly, without adding instructions or latency, our intern Felipe Gomez-Frittelli, of Carnegie Mellon University, was able to reduce the VGPR counts to 7, 24 and 24, respectively.  

*Slide step*

This eliminated VGPR count as a bottleneck, elevating us to 10 waves, per Layla Mah's helpful wave to VGPR count correllation chart.  

*Slide*

Unfortunately, we were quite annoyed that while our waves look a little tighter, utilization did not go up.

# Wave launch rate

*Slide*

This is where AMD stepped in to help.  They let us know that GCN launches vertex, hull and domain shader waves at a rate of one control point per clock, per shader engine.

With 64 threads per wave, the shader engine can launch one new wave of each type every 64 cycles.

With the Playstation 4's 9 CUs per shader engine, and 4 SIMDs per CU, there are 36 clients for those swaves.  That means that an individual SIMD is going to receive a new wave from the shader engine roughly every 2300 cycles.

In our Catmull Clark pipeline, the hand coded assembly waves take about 2000 cycles to execute, start to finish.  Thus, a given SIMD will not receive a new VS, HS or DS wave before it has time to finish the prior.  This would appear to set an inescapable occupancy limit of 1.

In lit shaders, this is not the end of the world, as there are pixel shader waves to fill the gaps.  But in depth only rendering, there is nothing else for the SIMDs to do.

# Async compute

This is where async compute comes into play.

If we limit depth only rendering to just a few CUs and dedicate the remainder to async compute dispatches, the SIMDs become fully saturated.

We found that we could remove 3 CUs per shader engine from graphics processing without negatively affecting depth only performance.

*Slide*

Alternately, we can mix async compute with tessellation waves together in the same SIMDs, and let the async compute waves fill the gaps between the tessellation waves.

I believe that tessellation aside, in order to saturate the GPU for depth only rendering, packing async compute into underutilized CUs is essential.  

*Slide*

In Call of Duty: Ghosts, we run nearly all of our compute shader work on the async pipe, including the hull shader support that I discussed in high level optimization.  

An open question is what else to pack there?  We don't want to waste precious GPU resources with work that can be done efficiently by the CPU.

In my mind, a good candidate would be running one frame's post FX, as compute shaders, in parallel with the next frame's depth only rendering.  That's something the GPU has to do anyway, and it will likely cover all the depth only passes, soaking up those idle CUs.

# Vertex shader uselessness

One last GCN perfomance caveat to mention.  Despite what you might imagine from the spec, the results of the vertex shader are not cached by the hardware before being fed into the hull shader.

Our patches have 16 control points, and 12 are typically shared between consecutive patches.  

We initially worked to move all redundant calculations into the vertex shader, but found this to be a net performance loss on GCN, and ended up moving it all into the compute or hull shaders.

# Performance results

So how did we do on Ghosts?  

This slide contrasts the viewmodel, meaning the player's hands and weapon, between Xbox 360 and Xbox One.  

Despite more complex geometry, higher resolution, more complicated lighting, and being entirely modeled of tessellated subdivision surfaces, we managed to reduce the budget for the viewmodel, leaving more room for other parts of the frame.

World displacement
==================

The next part of my presentation discusses our second tessellation pipeline, world displacement.

I'm going to present this work as a fast overview, without going near the same level of detail as the subdivision surfaces pipeline.

# Scalar displacement maps

In Call of Duty: Ghosts, we supported signed scalar displacement maps on terrain surfaces.  

Artists can paint displacement by hand, or have the pipeline derive height using iterative analysis of the normal map.  Simply applying a material with displacement to geometry is all that's required to use the pipeline.

*Slide*

Our world is made of low polygon triangulated geometry, which is composed of multiple texture layers authored by the artists.  As artists stack up texture layers, the displacement maps are composited as well.

World surfaces with displacement are drawn using hardware tessellated triangles.  As in the subdivision surfaces pipeline, the hull shader is supported by a compute shader running the expensive calculations in the async compute pipe.

# Parallax

Parallax mapping helped to smooth out some of the popping we would see when close to tessellated geometry.

Parallax mapping is fairly simple and cheap- you sample the displacement map at the pixel, and then use that height to extrude the base geometry to an elevated plane, re-intersect the eye ray with that plane, and sample the color map, normal map, etc. from there.

This technique was invented by Paul Edelstein, and he calls it "hybrid displacement mapping", or applying per-pixel parallax mapping to smooth out displacement sampling artifacts from hardware tessellation.

# Cracks

For cracks in dispaced geometry, we adopted two solutions.  When edge normals are smooth, implying the artists intended smooth lighting, we use phong smoothing to smooth the geometry as well.

When normals are disjoint, we displace the surfaces along their normals, and the map compiler inserts edge geometry to fill in the cracks.  The edge geometry inherits one normal from one face, and its other normal from the other face, resulting in a smooth interpolation.  When the faces have different materials, the gap geometry is a blend between them.

Our crack filling algorithm is also used to fill gaps between displaced and non-displaced geometry.

# Near tess

For performance on consoles and lower spec PCs, we disable tessellation in the distance.  You get full tessellation up to a fixed range, then tessfactors lerp down to 1, after which we render with standard vertex and pixel shaders.

# Demo

Now I'm going to give a demonstration of a production level called Jungle Ghosts, running on my laptop, utilizing both subdivision surfaces and displacement maps.

When devmapping, do

r_imageQuality 2
set start stream
devmap jungle_ghosts

# Thanks

Jake Rowell
John Dobbie
Riccard Linde

Paul Edelstein
Andrew Aye
Michael Vance
Matthias Niessner
Jens Raab
Kefei Lei
Maceij Kot
Felipe Gomez-Frittelli
