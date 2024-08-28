# Finite Element Method (FEM)
The Finite Element Method (FEM) is a numerical technique used for solving problems in engineering analysis and simulation. It is widely applied in the calculation of stresses, deformations, heat transfer, and other physical phenomena in complex geometries and materials. The main idea of FEM is to divide a complex domain into simpler, finite elements, for which equations and solutions can be easily formulated.

## Main Steps of the Finite Element Method

### 1. Domain Discretization (Meshing)
In this step, the domain under study is divided into many small, finite elements, which can take various shapes such as triangular, quadrilateral, tetrahedral, etc. In our project, triangular elements are used. Nodes are placed at the vertices of the elements, and the properties of the elements are approximated by functions at these nodes. Meshing simplifies complex geometries and creates a mathematical model that can be processed using numerical methods. Discretization is a critical step because the quality of the mesh directly affects the accuracy and stability of the solution.

### 2. Formulation of Elemental Equations
After meshing the domain, equations describing the behavior within each element are formulated. These equations may include the heat transfer matrix, stiffness, or other properties depending on the type of problem. In our project, an element matrix (heat transfer/stiffness) is created based on the coordinates of the element nodes. The formulation of elemental equations allows for the consideration of local physical characteristics and ensures modeling accuracy at the individual element level. These equations form the basis for further assembly into a global system of equations.

### 3. Assembly of Global Matrices
The elemental matrices obtained in the previous step are assembled into global matrices for the entire domain. These are global systems of equations that describe the behavior of the entire studied domain. In the project, a global matrix (heat transfer/stiffness) is assembled by combining the elemental matrices for all elements. Assembling global matrices is a complex and resource-intensive process, especially for large systems, and requires precise data organization to ensure correct calculations and matrix symmetry.

### 4. Application of Boundary Conditions
After assembling the global matrix, boundary conditions must be defined and applied to the global equations. Boundary conditions may include fixed values (Dirichlet) or specified fluxes (Neumann). In our project, boundary conditions are applied to the global stiffness and heat transfer matrices, as well as to the external force vector. Applying boundary conditions is crucial for obtaining a correct solution, as they define the interaction of the system with the external environment and fix variables at the boundaries of the studied domain.

### 5. Solving the System of Equations
At this stage, the system of linear equations is solved to find the values of the variables of interest at the nodes. In our project, the `np.linalg.solve` function is initially used to solve the system of equations, which allows finding displacements or other quantities of interest at the nodes. Solving the system of equations is the most resource-intensive step and often requires the use of specialized methods and algorithms to ensure numerical stability and computational efficiency. Therefore, this part focuses on optimization using GPU-based computations.

### 6. Interpretation and Visualization of Results
The obtained analysis results are interpreted and visualized for ease of understanding and further use. In our project, the results can be visualized using visualization functions such as `matplotlib`. Visualization allows for a clear representation of variable distributions, identification of potential anomalies, and detailed analysis of system behavior. This is the final stage, which allows for evaluating the correctness and adequacy of the solution in the context of the given problem.


# Allocation of Time and Computational Resources for Each Stage of the Finite Element Method
The time and computational resources required for each stage of the Finite Element Method (FEM) depend on the complexity of the problem, mesh size, number of nodes and elements, as well as the algorithms and computational power used. Below is an approximate allocation of resources for each stage.

* Domain Discretization (Meshing)
* * **Time:** 5-10%
* * **Computational Resources:** Low
* * **Description:** This stage involves mesh generation, which is usually performed once and requires relatively little time and computational resources. The complexity of this stage depends on the geometry of the domain and the required accuracy.

* Formulation of Elemental Equations
* * **Time:** 10-15%
* * **Computational Resources:** Medium
* * **Description:** Formulating the element matrices requires calculations for each element. These computations can be parallelized, but for large meshes, this stage can take a significant amount of time.

* Assembly of Global Matrices
* * **Time:** 10-20%
* * **Computational Resources:** High
* * **Description:** The assembly of the global matrix involves combining all the elemental matrices into one large matrix. This process requires significant computational resources and time, especially for large problems.

* Application of Boundary Conditions
* * **Time:** 5-10%
* * **Computational Resources:** Low
* * **Description:** Applying boundary conditions is typically quick, as it involves modifying individual rows and columns in the global matrix and the external force vector.

* Solving the System of Equations
* * **Time:** 40-50%
* * **Computational Resources:** Very High
* * **Description:** Solving the system of linear equations is the most resource-intensive stage. Depending on the problem size and the solution method (e.g., direct methods or iterative), this stage may take the majority of the time and require significant computational resources.

* Interpretation and Visualization of Results
* * **Time:** 5-10%
* * **Computational Resources:** Low
* * **Description:** Analyzing and visualizing the results requires time for data processing and creating graphs. This stage can vary depending on the complexity of the visualization and the amount of data.

Summary:
| Stage                                    | Approximate Time Allocation | Approximate Computational Resources |
|------------------------------------------|-----------------------------|-------------------------------------|
| Domain Discretization                    | 5-10%                       | Low                                 |
| Formulation of Elemental Equations       | 10-15%                      | Medium                              |
| Assembly of Global Matrices              | 10-20%                      | High                                |
| Application of Boundary Conditions       | 5-10%                       | Low                                 |
| Solving the System of Equations          | 40-50%                      | Very High                           |
| Interpretation and Visualization of Results | 5-10%                    | Low                                 |


# Technical Specifications of the System
The calculations were performed on a laptop with the following specifications:
* Processor: Intel Core i7-12650H
* Graphics Processor: NVIDIA GeForce 4060 Laptop
* 32 GB of RAM

# Step-by-Step Implementation of the Finite Element Method (for Heat Transfer Simulation)
## Domain Discretization (Meshing)
Several functions were written for various purposes and tasks in numerical methods.
### Regular Triangular Mesh in a Rectangular Domain
A triangular mesh (using rectangles divided by a diagonal) is simple to implement and suitable for domains with regular rectangular boundaries. It is convenient for initial estimates and quick preliminary modeling, providing ease in data handling.
The function that creates a mesh of regular triangular elements **`(src/fem/mesh/create_regular_triangular_mesh_in_rectangle)`**:
```python
def create_regular_triangular_mesh_in_rectangle(x_min, x_max, y_min, y_max, nx, ny):
    """
    Creates a regular triangular mesh in rectangular area.

    Parameters:
    x_min (float): Minimum value along the x-axis.
    x_max (float): Maximum value along the x-axis.
    y_min (float): Minimum value along the y-axis.
    y_max (float): Maximum value along the y-axis.
    nx (int): Number of nodes along the x-axis.
    ny (int): Number of nodes along the y-axis.

    Returns:
    tuple: Grid nodes and elements.
    """
    x = np.linspace(x_min, x_max, nx)
    y = np.linspace(y_min, y_max, ny)
    xx, yy = np.meshgrid(x, y)
    nodes = np.vstack([xx.ravel(), yy.ravel()]).T
    elements = []

    for i in range(ny - 1):
        for j in range(nx - 1):
            n1 = i * nx + j
            n2 = n1 + 1
            n3 = n1 + nx
            n4 = n3 + 1
            elements.append([n1, n2, n4])
            elements.append([n1, n4, n3])

    return nodes, np.array(elements)
```
The function performs two main tasks: creating mesh nodes and creating mesh elements.
Creating mesh nodes:
Using **`np.linspace`**, evenly distributed points are created along the x and y axes, and then `np.meshgrid` is used to create a grid from these points, after which the nodes are combined into a single array, where each row represents the coordinates of one node.
Creating mesh elements:
Elements are created by iterating over all nodes except those on the grid boundaries. Each square is divided into two triangles (or into two rectangular elements, depending on the requirements). The element list is populated with the indices of the nodes that make up each element.

The function returns the coordinates of the nodes and the elements assembled from them as two `numpy.ndarray` arrays. Overall, they are suitable for console output and demonstration call:
```python
node_coords, elements = create_regular_triangular_mesh_in_rectangle(0, 1, 0, 1, 5, 5)
```
will look like:
```Markdown
[[0.   0.  ]
 [0.25 0.  ]
 [0.5  0.  ]
 [0.75 0.  ]
 [1.   0.  ]
 [0.   0.25]
 [0.25 0.25]
 [0.5  0.25]
 [0.75 0.25]
 [1.   0.25]
 [0.   0.5 ]
 [0.25 0.5 ]
 [0.5  0.5 ]
 [0.75 0.5 ]
 [1.   0.5 ]
 [0.   0.75]
 [0.25 0.75]
 [0.5  0.75]
 [0.75 0.75]
 [1.   0.75]
 [0.   1.  ]
 [0.25 1.  ]
 [0.5  1.  ]
 [0.75 1.  ]
 [1.   1.  ]]
[[ 0  1  6]
 [ 0  6  5]
 [ 1  2  7]
 [ 1  7  6]
 [ 2  3  8]
 [ 2  8  7]
 [ 3  4  9]
 [ 3  9  8]
 [ 5  6 11]
 [ 5 11 10]
 [ 6  7 12]
 [ 6 12 11]
 [ 7  8 13]
 [ 7 13 12]
 [ 8  9 14]
 [ 8 14 13]
 [10 11 16]
 [10 16 15]
 [11 12 17]
 [11 17 16]
 [12 13 18]
 [12 18 17]
 [13 14 19]
 [13 19 18]
 [15 16 21]
 [15 21 20]
 [16 17 22]
 [16 22 21]
 [17 18 23]
 [17 23 22]
 [18 19 24]
 [18 24 23]]
```

To better understand, let's apply visualization using `matplotlib` (see below for more details on visualization functions):
![image](https://github.com/user-attachments/assets/60f7aa58-5dbb-4f4d-ad73-bcc247424a68)
_Nodes_

![image](https://github.com/user-attachments/assets/066f1aa7-6098-4936-aae1-1a4e2fef451e)
_Elements_

### Random Triangular Mesh
A random triangular mesh is useful for tasks that require a statistical distribution of points or modeling irregular regions. It also helps to test the robustness of numerical methods to different point distributions.
The function that creates a random triangular mesh in a rectangular domain: **`(src/fem/mesh/create_random_triangular_mesh_in_rectangle)`**:
```python
def create_random_triangular_mesh_in_rectangle(x_min, x_max, y_min, y_max, num_points, seed=None):
    """
    Creates a triangular mesh using Delaunay triangulation in a rectangular area.

    Parameters:
    x_min (float): Minimum value along the x-axis.
    x_max (float): Maximum value along the x-axis.
    y_min (float): Minimum value along the y-axis.
    y_max (float): Maximum value along the y-axis.
    num_points (int): Number of random points in the region.
    seed (int, optional): Seed for the random number generator. Defaults to None.

    Returns:
    tuple: Mesh nodes and elements.
    """
    if seed is not None:
        np.random.seed(seed)

    points = np.random.rand(num_points, 2)
    points[:, 0] = points[:, 0] * (x_max - x_min) + x_min
    points[:, 1] = points[:, 1] * (y_max - y_min) + y_min

    # Creating Delaunay triangulation
    tri = scipy.spatial.Delaunay(points)

    # Mesh nodes are the coordinates of the points
    nodes = points

    # Mesh elements are the indices of the points that form the triangles
    elements = tri.simplices

    return nodes, elements
```

In this function, points are generated in the range [0, 1], then scaled to lie within the region [x_min, x_max] x [y_min, y_max]. Then, `scipy.spatial.Delaunay` is used to create a triangulation from the generated points. Delaunay triangulation is a method of dividing a set of points into triangles so that no point is inside the circumcircle around any triangle. The result is a `Delaunay` object that contains information about the triangulation. Mesh nodes are the coordinates of the generated points, and mesh elements are the indices of the points that form the triangles. `tri.simplices` returns an array of indices where each triangle is represented by three node indices. The returned nodes and elements are similar in form to the values returned by the previous function. An example of visualizing a mesh created this way:

![image](https://github.com/user-attachments/assets/31d62edb-d66c-4683-8f32-237c9ac37bc9)
_Nodes_

![image](https://github.com/user-attachments/assets/28b0a85b-cdc1-4f13-a217-5aef557f6231)
_Elements_

### Random Triangular Mesh in a Polygonal Domain
The domain to be meshed into finite elements is not always rectangular. Therefore, a more general function was written that can mesh domains other than rectangles into triangular elements - to define the boundaries of the meshed area, the function is passed a list of coordinates of the polygon's vertex points. The function that creates a random triangular mesh in a polygonal domain **`(src/fem/mesh/create_random_triangular_mesh_in_polygon)`**:
```python
def create_random_triangular_mesh_in_polygon(vertices, num_points):
    """
    Creates a triangular mesh using Delaunay triangulation in the area bounded by a given polygon

    Parameters:
    vertices (list of tuple of float): The coordinates of the polygon's vertices.
    num_points (int): The number of random points inside the polygon.

    Returns:
    tuple: The mesh nodes and elements.
    """
    # Create a polygon based on vertices
    poly = np.array(vertices)
    poly_path = scipy.spatial.Delaunay(poly)

    # Generate random points inside a given polygon
    points = []
    while len(points) < num_points:
        random_point = np.random.rand(1, 2)
        random_point[:, 0] = random_point[:, 0] * (poly[:, 0].max() - poly[:, 0].min()) + poly[:, 0].min()
        random_point[:, 1] = random_point[:, 1] * (poly[:, 1].max() - poly[:, 1].min()) + poly[:, 1].min()
        if poly_path.find_simplex(random_point) >= 0:
            points.append(random_point[0])

    points = np.array(points)

    # Add polygon vertices to points
    points = np.vstack([points, poly])

    # Perform triangulation
    tri = scipy.spatial.Delaunay(points)
    nodes = points
    elements = tri.simplices

    return nodes, elements
```

The function call might look like this:
```python
    # Coordinates of the vertices of a pentagon (non-standard shape)
    vertices = [(0, 0), (2, 1), (1, 3), (0.5, 2), (1, 1)]

    # Number of random points inside the polygon
    num_points = 30

    # Call the function to create the mesh
    nodes, elements = create_random_triangular_mesh_in_polygon(vertices, num_points)

    plot_mesh(nodes, elements)
    plot_elements(nodes, elements)
```

Visualization results:

![image](https://github.com/user-attachments/assets/6504a27c-2557-466f-9bb4-296a12d641fc)
_Nodes_

![image](https://github.com/user-attachments/assets/04d1c9d2-ea2b-4fd3-984e-ce45bb509265)
_Elements_

### Adaptive Triangular Mesh in a Polygonal Domain
The problem with random meshes is that the meshing is uneven, and as a result of randomization, some elements are created large, while others (where more points are generated) are small. One of the options for more even distribution of points in the area is to perform adaptive meshing, where some points are generated randomly, and the rest are generated in areas where they are lacking (local mesh refinement is performed). This allows for efficient solving of tasks with high detail requirements. For this task, a function was created **`(src/fem/mesh/create_adaptive_triangular_mesh_in_polygon)`**:
```python
def create_adaptive_triangular_mesh_in_polygon(polygon_vertices, initial_num_points, refinement_criteria):
    """
    Creates an adaptive triangular mesh from a given polygon using Delaunay triangulation and a refinement criterion.

    Parameters:
    polygon_vertices (np.ndarray): Polygon vertex coordinates (Mx2).
    initial_num_points (int): Initial number of random points in the region.
    refinement_criteria (callable): Function to determine whether an element needs to be refined.

    Returns:
    tuple: Grid nodes and elements.
    """
    # Generate initial random points inside the polygon
    points = np.random.rand(initial_num_points, 2)
    min_x, min_y = polygon_vertices.min(axis=0)
    max_x, max_y = polygon_vertices.max(axis=0)
    points[:, 0] = points[:, 0] * (max_x - min_x) + min_x
    points[:, 1] = points[:, 1] * (max_y - min_y) + min_y

    # We leave only those points that are inside the polygon
    path = Path(polygon_vertices)
    points = points[path.contains_points(points)]

    # Adding polygon vertices to points
    points = np.vstack((points, polygon_vertices))

    # Performing Delaunay triangulation
    tri = scipy.spatial.Delaunay(points)

    def refine(points, simplices):
        new_points = []
        for simplex in simplices:
            vertices = points[simplex]
            centroid = vertices.mean(axis=0)
            if refinement_criteria(vertices):
                new_points.append(centroid)
        if new_points:
            points = np.vstack([points, new_points])
            tri = scipy.spatial.Delaunay(points)
            return points, tri.simplices
        else:
            return points, simplices

    points, elements = refine(points, tri.simplices)
    while len(points) < initial_num_points * 2:
        points, elements = refine(points, elements)

    return points, elements

def refinement_criteria(vertices):
    """
    Takes the coordinates of the vertices of an element and returns True if the element needs to be refined
    This criterion is based on the length of the side of the element
    """
    max_edge_length = 0.2
    for i in range(len(vertices)):
        for j in range(i+1, len(vertices)):
            edge_length = np.linalg.norm(vertices[i] - vertices[j])
            if edge_length > max_edge_length:
                return True
    return False
```
In this function, random points are generated within a rectangular area covering the polygon. Only those points that are inside the polygon remain, after which the vertices of the polygon itself are added to them. Delaunay triangulation is then performed to create the initial mesh. After that, the mesh is refined using the `refine` function based on the refinement criterion until the number of points doubles relative to the initial number. As a refinement criterion, it is suggested to use the `refinement_criteria` function, which for each element decides whether refinement of the given element is necessary based on the length of the side of that element. If refinement is necessary, the centroid of the current element is added to the list of points.

Example usage of this function:
```python
    # Coordinates of the vertices of a pentagon (non-standard shape)
    vertices = np.array([(0, 0), (2, 1), (1, 3), (0.5, 2), (1, 1)])

    initial_num_points = 15

    nodes, elements = create_adaptive_triangular_mesh_in_polygon(vertices, initial_num_points,
                                                                 refinement_criteria)
    plot_mesh(nodes, elements, title="Adaptive Triangular Mesh in Polygon")

```

Visualization results:

![image](https://github.com/user-attachments/assets/bf27cc1d-ee9d-47a2-bb23-d0965ef277d3)

## Visualization of the Region Meshing Results
For visualizing the mesh of elements created in the previous step, 2 functions were created. Both allow you to see how the region is divided into elements; the first function **`(src/fem/mesh/plot_mesh)`** focuses on the placement of nodes (with their numbering for convenience), while the second **`(src/fem/mesh/plot_elements)`** allows you to see the elements themselves with numbering. The functions:
```python
def plot_mesh(nodes, elements, title="Mesh Visualization"):
    """
    Visualizes a mesh and numbers the nodes.

    Parameters:
    nodes (np.ndarray): Node coordinates.
    elements (np.ndarray): Grid elements.
    title (str): Plot title.
    """
    plt.figure(figsize=(10, 10))
    for element in elements:
        polygon = plt.Polygon(nodes[element], edgecolor='k', facecolor='none')
        plt.gca().add_patch(polygon)

        # Adding element node numbers
        for node_index in element:
            node = nodes[node_index]
            plt.text(node[0] + 0.01, node[1] + 0.01, str(node_index), fontsize=12,
                     ha='center', va='center', color='blue',
                     bbox=dict(facecolor='white', edgecolor='none', pad=1))

    plt.plot(nodes[:, 0], nodes[:, 1], 'ro')  # Узлы
    plt.title(title)
    plt.gca().set_aspect('equal', adjustable='box')
    plt.xlabel('X')
    plt.ylabel('Y')
    plt.show()


def plot_elements(nodes, elements, title="Element Visualization"):
    """
    Visualizes mesh elements by connecting points into elements.

    Parameters:
    nodes (np.ndarray): Node coordinates.
    elements (np.ndarray): Grid elements.
    title (str): Plot title.
    """
    plt.figure(figsize=(10, 10))

    for i, element in enumerate(elements):
        # Uniting points into elements
        for j in range(len(element)):
            start_node = nodes[element[j]]
            end_node = nodes[element[(j + 1) % len(element)]]
            plt.plot([start_node[0], end_node[0]], [start_node[1], end_node[1]], 'k-')

        # Find the center of the element and add the ordinal number
        element_center = np.mean(nodes[element], axis=0)
        plt.text(element_center[0], element_center[1], str(i), color='blue', fontsize=12, ha='center', va='center')

    plt.plot(nodes[:, 0], nodes[:, 1], 'ro')  # Nodes
    plt.title(title)
    plt.gca().set_aspect('equal', adjustable='box')
    plt.xlabel('X')
    plt.ylabel('Y')
    plt.show()
```

## Calculation of Element Conductivity Matrices and Assembly of the Global Conductivity Matrix
The next step in the finite element method differs depending on what needs to be modeled. To start, we will use the FEM to model heat transfer in a homogeneous solid in two dimensions. For this, it is necessary to create an element conductivity matrix for each element and then assemble the global conductivity matrix from them.

The element conductivity matrix $k_{e}$ represents a matrix that describes the thermal behavior within a single finite element, usually triangular in the 2D case. It is based on the thermal conductivity properties of the material and the geometry of the element. The following steps are required to compute the element conductivity matrix:
* The coordinates of the element's nodes are used to determine its geometry.
* The area of the triangular element is calculated.
* A matrix $\mathbf{B}$ is constructed, which is used to transform local coordinates into global ones.
* The element conductivity matrix is computed as $\\mathbf{k}_e = k \\cdot A \\cdot (\\mathbf{B}^T \\cdot \\mathbf{B})$, where $k$ is the thermal conductivity coefficient, $A$ is the area of the element, and $\\mathbf{B}$ is the gradient matrix.

To create the element conductivity matrix, the following function was written **`(src/fem/conductivity/conductivity_matrix/element_conductivity_matrix)`**:
```python
def element_conductivity_matrix(k, coords):
    """
    Calculates the elemental conductivity matrix for a triangular element.

    Parameters:
    k (float): Thermal conductivity of the material.
    coords (np.ndarray): Element node coordinates (3x2).

    Returns:
    np.ndarray: Elemental conductivity matrix (3x3).
    """
    x1, y1 = coords[0]
    x2, y2 = coords[1]
    x3, y3 = coords[2]

    # Calculating the area of an element
    A = 0.5 * np.abs(np.linalg.det(np.array([
        [1, x1, y1],
        [1, x2, y2],
        [1, x3, y3]
    ])))

    # Matrix B for heat transfer
    B = np.array([
        [y2 - y3, y3 - y1, y1 - y2],
        [x3 - x2, x1 - x3, x2 - x1]
    ]) / (2 * A)

    # Elemental conductivity matrix
    ke = (k * A) * (B.T @ B)

    return ke
```

The main steps in this function:
* Extract the coordinates of the triangular element's nodes.
* Compute the element's area using the determinant of a matrix formed from the node coordinates.
* Create the matrix $\\mathbf{B}$, which is used for heat transfer.
* Compute the element conductivity matrix $k_{e}$ using the thermal conductivity coefficient $k$ and the element area $\\mathbf{A}$.

The global conductivity matrix ($\\mathbf{K}$) is a matrix that combines the thermal conductivity properties of all finite elements into a single system that describes the thermal behavior of the entire model.
The assembly of the global conductivity matrix is carried out as follows. We start with an empty matrix of size $\\mathbf{N}\\mathbf{x}\\mathbf{N}$, where $\\mathbf{N}$ is the number of nodes in the model. For each finite element, its element conductivity matrix $k_{e}$ is computed. The values from this matrix are added to the corresponding positions in the global conductivity matrix $\\mathbf{K}$. During the assembly process, node indices are used to correctly place the values from the element matrix into the global matrix.

To create the global conductivity matrix, the following function was written **`(src/fem/conductivity/conductivity_matrix/assemble_global_conductivity_matrix)`**:
```python
def assemble_global_conductivity_matrix(elements, node_coords, k):
    """
    Builds a global conductivity matrix from element matrices.

    Parameters:
    elements (list of list of int): List of elements, each specified as a list of node indices.
    node_coords (np.ndarray): Node coordinates (Nx2).
    k (float): Thermal conductivity of the material.

    Returns:
    np.ndarray: Global conductivity matrix (N x N).
    """
    N = len(node_coords)
    K_global = np.zeros((N, N))

    for element in elements:
        coords = node_coords[element]
        ke = element_conductivity_matrix(k, coords)

        for i in range(3):
            for j in range(3):
                K_global[element[i], element[j]] += ke[i, j]

    return K_global
```

An example of how to use the function:
```python
node_coords = np.array([[0, 0], [1, 0], [1, 1], [0, 1]])
    elements = [[0, 1, 2], [0, 2, 3]]
    k = 1.0
    K_global = assemble_global_conductivity_matrix(elements, node_coords, k)
    print(K_global)
```

Result:
```Markdown
[[ 1.  -0.5  0.  -0.5]
 [-0.5  1.  -0.5  0. ]
 [ 0.  -0.5  1.  -0.5]
 [-0.5  0.  -0.5  1. ]]
```

## Applying Boundary Conditions
The next step is to apply boundary conditions to the global conductivity matrix we created. This mechanism will allow us to set initial values, in our case, fixed temperatures at certain nodes of the mesh. The algorithm for applying boundary conditions is straightforward:
For each fixed node, all elements of the row and column in the global conductivity matrix $\\mathbf{K}$ corresponding to this node are set to zero. Additionally, the diagonal element of the conductivity matrix corresponding to this node is set to one. Moreover, the value in the right-hand side vector $\\mathbf{F}$ for this node is set to the corresponding fixed temperature.

The function that implements this mechanism **`(src/fem/conductivity/boundary_conditions/apply_boundary_conditions)`**:
```python
def apply_boundary_conditions(K, F, fixed_nodes, fixed_temperatures):
    """
    Applies boundary conditions to a system of equations for heat transfer.

    Parameters:
    K (np.ndarray): Global conductivity matrix.
    F (np.ndarray): Right-hand side vector.
    fixed_nodes (list of int): List of fixed node indices.
    fixed_temperatures (list of float): Fixed node temperatures.

    Returns:
    np.ndarray, np.ndarray: Modified conductivity matrix and right-hand side vector.
    """
    for i, node in enumerate(fixed_nodes):
        K[node, :] = 0
        K[:, node] = 0
        K[node, node] = 1
        F[node] = fixed_temperatures[i]
    return K, F
```

An example of how to use the function:
```python
    # Example of coordinates of nodes and elements
    node_coords = np.array([
        [0, 0], [1, 0], [2, 0],
        [0, 1], [1, 1], [2, 1],
        [0, 2], [1, 2], [2, 2]
    ])
    elements = [
        [0, 1, 4], [0, 4, 3], [1, 2, 5], [1, 5, 4],
        [3, 4, 7], [3, 7, 6], [4, 5, 8], [4, 8, 7]
    ]

    # Coefficient of thermal conductivity
    k = 1.0

    # Assembling the global conductivity matrix
    K_global = assemble_global_conductivity_matrix(elements, node_coords, k)

    # Right hand side vector
    F = np.zeros(len(node_coords))

    # Application of boundary conditions
    fixed_nodes = [0, 2, 6, 8]
    fixed_temperatures = [100.0, 100.0, 50.0, 50.0]
    K_global_bc, F_bc = apply_boundary_conditions(K_global, F, fixed_nodes, fixed_temperatures)

    print("Global conductivity matrix with boundary conditions:\n", K_global_bc)
    print("Vector of right-hand sides with boundary conditions:\n", F_bc)
```

Result:
```Markdown
Global conductivity matrix with boundary conditions:
 [[ 1.  0.  0.  0.  0.  0.  0.  0.  0.]
 [ 0.  2.  0.  0. -1.  0.  0.  0.  0.]
 [ 0.  0.  1.  0.  0.  0.  0.  0.  0.]
 [ 0.  0.  0.  2. -1.  0.  0.  0.  0.]
 [ 0. -1.  0. -1.  4. -1.  0. -1.  0.]
 [ 0.  0.  0.  0. -1.  2.  0.  0.  0.]
 [ 0.  0.  0.  0.  0.  0.  1.  0.  0.]
 [ 0.  0.  0.  0. -1.  0.  0.  2.  0.]
 [ 0.  0.  0.  0.  0.  0.  0.  0.  1.]]
Vector of right-hand sides with boundary conditions:
 [100.   0. 100.   0.   0.   0.  50.   0.  50.]
```

## Solving the System of Equations
Now, let's combine the previously written functions to obtain a system of equations, and then solve it. To accomplish these tasks, the following function was written **`(src/fem/conductivity/solve_fem/solve_fem_heat_transfer)`**:
```python
def solve_fem_heat_transfer(node_coords, elements, k, fixed_nodes, fixed_temperatures, heat_sources):
    """
    Solves a finite element heat transfer problem.

    Parameters:
    node_coords (np.ndarray): Node coordinates (Nx2).
    elements (list of list of int): List of elements, each specified as a list of node indices.
    k (float): Thermal conductivity of the material.
    fixed_nodes (list of int): List of indices of fixed nodes.
    fixed_temperatures (list of float): List of temperatures for fixed nodes.
    heat_sources (np.ndarray): Vector of heat flows (N).

    Returns:
    np.ndarray: Vector of temperatures (N).
    """
    K_global = assemble_global_conductivity_matrix(elements, node_coords, k)
    F = heat_sources.copy()

    # Application of boundary conditions
    K_global, F = apply_boundary_conditions(K_global, F, fixed_nodes, fixed_temperatures)

    # Solution of a system of equations
    temperatures = np.linalg.solve(K_global, F)
    return temperatures
```

In this function, the global conductivity matrix is assembled, boundary conditions are applied, and then the function solves the system of linear equations to find the temperatures at the mesh nodes using `np.linalg.solve`.
An example of how to use the function:
```python
    node_coords = np.array([
        [0, 0], [1, 0], [2, 0], [3, 0],
        [0, 1], [1, 1], [2, 1], [3, 1],
        [0, 2], [1, 2], [2, 2], [3, 2],
        [0, 3], [1, 3], [2, 3], [3, 3]
    ])

    elements = [
        [0, 1, 5], [0, 5, 4], [1, 2, 6], [1, 6, 5], [2, 3, 7], [2, 7, 6],
        [4, 5, 9], [4, 9, 8], [5, 6, 10], [5, 10, 9], [6, 7, 11], [6, 11, 10],
        [8, 9, 13], [8, 13, 12], [9, 10, 14], [9, 14, 13], [10, 11, 15], [10, 15, 14]
    ]

    k = 1.0

    # Boundary conditions: we record temperatures only at corner nodes and one internal node
    fixed_nodes = [0, 3, 12, 15]
    fixed_temperatures = [100.0, 100.0, 0.0, 0.0]

    # Heat sources: setting uniform heat distribution
    heat_sources = np.zeros(len(node_coords))
    heat_sources[5] = 75.0  # Example of an internal heat source

    temperatures = solve_fem_heat_transfer(node_coords, elements, k, fixed_nodes, fixed_temperatures, heat_sources)

    print("Temperatures in nodes:\n", temperatures)
```

Result:
```Markdown
Temperatures in nodes:
 [100.          27.01048951  19.01223776 100.          27.01048951
  44.51486014  24.51923077  15.60314685  19.01223776  24.51923077
  18.94667832  13.37412587   0.          15.60314685  13.37412587
   0.        ]
```

## Visualization of Calculation Results
The resulting values (in this case, temperatures) have been computed, and now it's time to display them in a convenient format. For this purpose, the `matplotlib` module was used. The function that performs graphical representation of the results **`(src/fem/conductivity/solve_fem/visualize_results)`**:
```python
def visualize_heat_transfer(node_coords, elements, temperatures):
    """
    Visualizes the results of a heat transfer problem.

    Parameters:
    node_coords (np.ndarray): Node coordinates (Nx2).
    elements (list of list of int): List of elements, each specified as a list of node indices.
    temperatures (np.ndarray): Vector of temperatures (N).
    """
    plt.tricontourf(node_coords[:, 0], node_coords[:, 1], np.array(elements), temperatures, levels=14, cmap='coolwarm')
    plt.colorbar()
    plt.title("Temperature Distribution")
    plt.xlabel('X')
    plt.ylabel('Y')
    plt.gca().set_aspect('equal', adjustable='box')
    plt.show()
```

Example usage of all the above functions and visualization of the results:
```python
    np.random.seed(0)

    polygon_vertices = np.array([[0, 0], [3, 0], [3, 3], [0, 3]])
    initial_num_points = 10

    node_coords, elements = create_adaptive_triangular_mesh_in_polygon(polygon_vertices, initial_num_points,
                                                                       refinement_criteria)

    plot_mesh(node_coords, elements)
    plot_elements(node_coords, elements)

    # Heat transfer problem parameters
    k = 1.0
    fixed_nodes = [0, 1, 2, 3, 12, 13, 14, 15]
    fixed_temperatures = [100.0, 100.0, 100.0, 100.0, 0.0, 0.0, 0.0, 0.0]

    # Setting heat sources
    # np.random.seed(42)  # For reproducibility
    heat_sources = np.random.uniform(-10, 10, len(node_coords))

    # Solution of heat transfer problem
    temperatures = solve_fem_heat_transfer(node_coords, elements, k, fixed_nodes, fixed_temperatures, heat_sources)

    print("Temperatures in nodes:\n", temperatures)
    visualize_heat_transfer(node_coords, elements, temperatures)
```
![image](https://github.com/user-attachments/assets/3e7097b4-723e-4994-b9ca-92aedaad4331)

![image](https://github.com/user-attachments/assets/c6e14ba5-abe9-4e19-abb7-de422d951c8e)

![image](https://github.com/user-attachments/assets/8eb32e46-5975-4680-8b60-f4651b002556)

# Implementation of FEM for Deformation Modeling
Similar to the conductivity matrix and the functions for further processing it, we will write functions for the stiffness matrix. The principle of function operation when constructing and further processing matrices remains the same, with the adjustment for using different physical quantities and, consequently, different formulas. To view all the described functions, you can go to the **`src/fem/stiffness`** directory. Here, only the prototypes of these functions will be presented, indicating the parameters and return value. Functions for constructing the stiffness matrix:
```python
def element_stiffness_matrix(E, nu, coords):
    """
    Calculates the elemental stiffness matrix for a triangular element.

    Parameters:
    E (float): Young's modulus of the material.
    nu (float): Poisson's ratio of the material.
    coords (np.ndarray): Element node coordinates (3x2).

    Returns:
    np.ndarray: Elemental stiffness matrix (6x6).
    """

def assemble_global_stiffness_matrix(elements, node_coords, E, nu):
    """
    Builds a global stiffness matrix from element matrices.

    Parameters:
    elements (list of list of int): List of elements, each specified as a list of node indices.
    node_coords (np.ndarray): Node coordinates (Nx2).
    E (float): Young's modulus of the material.
    nu (float): Poisson's ratio of the material.

    Returns:
    np.ndarray: Global stiffness matrix (2N x 2N).
    """
```

Function for applying boundary conditions:
```python
def apply_boundary_conditions(K, F, fixed_nodes):
    """
    Applies boundary conditions to the system of equations.

    Parameters:
    K (np.ndarray): Global stiffness matrix.
    F (np.ndarray): Right-hand side vector.
    fixed_nodes (list of int): List of fixed node indices.

    Returns:
    np.ndarray, np.ndarray: Modified stiffness matrix and right-hand side vector.
    """
```

Function for solving the system of equations:
```python
def solve_fem(node_coords, elements, E, nu, fixed_nodes, forces):
    """
    Solves the problem using the finite element method.

    Parameters:
    node_coords (np.ndarray): Node coordinates (Nx2).
    elements (list of list of int): List of elements, each specified as a list of node indices.
    E (float): Young's modulus of the material.
    nu (float): Poisson's ratio of the material.
    fixed_nodes (list of int): List of fixed node indices.
    forces (np.ndarray): External force vector (2N).

    Returns:
    np.ndarray: Displacement vector (2N).
    """
```

Function for visualizing FEM results:
```python
def visualize_results(node_coords, elements, displacements, scale=1.0):
    """
    Visualizes the results of the FEM.

    Parameters:
    node_coords (np.ndarray): Node coordinates (Nx2).
    elements (list of list of int): List of elements, each specified as a list of node indices.
    displacements (np.ndarray): Displacement vector (2N).
    scale (float): Scale for displaying deformations.
    """
```

Example usage and results:
```python
    np.random.seed(0)

    # Example for a rectangular grid
    node_coords, elements = create_regular_triangular_mesh_in_rectangle(0, 1, 0, 1, 5, 5)

    # Visualization of the original mesh
    plot_mesh(node_coords, elements, "Rectangular Mesh")
    plot_elements(node_coords, elements, "Rectangular Mesh Elements")

    # Material parameters
    E = 210e9  # Young's modulus
    nu = 0.3  # Poisson's ratio

    # Application of forces and boundary conditions
    fixed_nodes = [0, 5]
    forces = np.zeros(2 * len(node_coords))
    forces[12] = -5e9  # Example of external forces

    # Solving the problem using the finite element method
    displacements = solve_fem(node_coords, elements, E, nu, fixed_nodes, forces)

    print(displacements)

    # Visualization of results
    visualize_results(node_coords, elements, displacements, scale=1.0)

```

```Markdown
[ 0.          0.         -0.00314786  0.01025238 -0.00403162  0.02346919
 -0.00444455  0.03568136 -0.0045181   0.04769397  0.          0.
 -0.01883453  0.00957473 -0.0173687   0.02356438 -0.01693511  0.0357227
 -0.01680388  0.04762042 -0.02515069 -0.0017056  -0.02651077  0.01348473
 -0.02822867  0.02372945 -0.02838745  0.0356234  -0.02838935  0.04738724
 -0.03932651 -0.00103209 -0.03952976  0.01290987 -0.03959649  0.02439376
 -0.03988373  0.03578221 -0.03994737  0.04737507 -0.05223777 -0.000873
 -0.05207868  0.01262915 -0.05156011  0.02443514 -0.05147906  0.03590454
 -0.0515221   0.04742157]
```
![image](https://github.com/user-attachments/assets/716e73fe-43bf-4326-a9e4-53123fde4e69)

![image](https://github.com/user-attachments/assets/d585189f-3a3d-4f83-9053-467917d1091a)

![image](https://github.com/user-attachments/assets/0484691d-28f6-4b63-bb7a-0f1a522012d8)


# Оптимизация
## Поиск возможных вариантов оптимизации
Для поиска возможных вариантов оптимизации расчетов при обработке сетки с высокой плотностью узлов каждая функция, принимающая участие в расчетах, была дополнена замерами времени с использованием модуля `datetime` (см. код в репозитории). Код основной функции `main` приобрел следующий вид для теста скорости расчетов:
```python
np.random.seed(0)

    # Define the vertices of the polygon (for simplicity, we use a square area)
    polygon_vertices = np.array([
        [0, 0], [3, 0], [3, 3], [0, 3]
    ])
    initial_num_points = 10000

    start_time = datetime.now()
    node_coords, elements = create_adaptive_triangular_mesh_in_polygon(polygon_vertices, initial_num_points,
                                                                       refinement_criteria)
    print("Initial number of nodes:", initial_num_points)
    print("Total number of nodes:", len(node_coords))

    print("Mesh creation time:", datetime.now() - start_time)
    k = 1.0

    # Setting fixed nodes and their temperatures
    fixed_nodes = list(range(50))
    fixed_temperatures = np.random.uniform(0, 100, len(fixed_nodes))

    # Initialization of heat sources
    heat_sources = np.zeros(len(node_coords))

    # Definition of heat source clusters
    clusters = [
        {"center": [0.5, 0.5], "radius": 0.5, "total_heat": 2000},
        {"center": [2.5, 0.5], "radius": 0.5, "total_heat": 2500},
        {"center": [1.5, 2.5], "radius": 0.5, "total_heat": 3000}
    ]

    # Assign heat to nodes within each cluster
    for cluster in clusters:
        nodes_in_cluster = [i for i, coord in enumerate(node_coords) if
                            np.linalg.norm(coord - cluster["center"]) < cluster["radius"]]
        heat_per_node = cluster["total_heat"] / len(nodes_in_cluster)
        for i in nodes_in_cluster:
            heat_sources[i] = heat_per_node

    temperatures = solve_fem_heat_transfer(node_coords, elements, k, fixed_nodes, fixed_temperatures, heat_sources)

    print("Temperatures in nodes:\n", temperatures)

    start_time = datetime.now()
    visualize_heat_transfer(node_coords, elements, temperatures)
    print("Heat transfer visualization time:", datetime.now() - start_time)
```

Результаты:
```Markdown
Initial number of nodes: 10000
Total number of nodes: 28579
Mesh creation time: 0:00:00.271789
Time taken to assemble global conductivity matrix:  0:00:00.923566
Time taken to apply boundary conditions:  0:00:00.036029
Time taken to solve a system of equations:  0:01:42.498571
Temperatures in nodes:
 [39.21729614  4.11565862 92.33005686 ... 62.60872207 59.73404441
 55.70487787]
Heat transfer visualization time: 0:00:00.570324

```

Из этого можно сделать вывод, что ожидаемо наиболее затратный процессом оказалось вычисление системы уравнений. Остальные операции, в том числе и процесс создания сетки, оказались сравнительно быстрыми. Поэтому, основное внимание в оптимизации метода конечных элементов (в реализации этого проекта) будет уделяться именно вариантам ускорения решения системы уравнений.

## Вычисление на GPU с использованием библиотеки `CuPy`
Один из вариантов ускорения вычислений - проводить их не на центральном процессоре, а задействовать для этого графический процессор. Для математических вычислений с использованием языка python есть библиотека `CuPy`, большинство функций которой написаны в совместимости в библиотекой `NumPy`. Это позволяет легко переносить код, написанный для NumPy, на CuPy. Кроме того, воспользуемся также библиотекой `SciPy`, которая также предоставляет возможность работать с матрицами NumPy, а также имеет свои методы оптимизации для систем уравнений, которые мы рассмотрим позже.

Итак, для сравнения быстродействия функций для вычисления системы уравнений, которые предлагают NumPy и CuPy, были написаны следующие функции (см. каталог **`benchmarking`**):
```python
def generate_large_system_numpy(size, seed):
    np.random.seed(seed)
    A = np.random.rand(size, size)
    B = np.random.rand(size)
    return A, B


def test_numpy_solve(size, seed):
    A, B = generate_large_system_numpy(size, seed)
    start_time = datetime.now()
    X = np.linalg.solve(A, B)
    end_time = datetime.now()
    return end_time - start_time

def generate_large_system_scipy(size, seed):
    sp.random.seed(seed)
    A = sp.random.rand(size, size)
    B = sp.random.rand(size)
    return A, B


def test_scipy_solve(size, seed):
    A, B = generate_large_system_scipy(size, seed)
    start_time = datetime.now()
    X = sp.linalg.solve(A, B)
    end_time = datetime.now()
    return end_time - start_time

def generate_large_system_cupy(size, seed):
    cp.random.seed(seed)
    A_cp = cp.random.rand(size, size)
    B_cp = cp.random.rand(size)
    return A_cp, B_cp


def test_cupy_solve(size, seed):
    A, B = generate_large_system_cupy(size, seed)
    start_time = datetime.now()
    X = cp.linalg.solve(A, B)
    cp.cuda.Stream.null.synchronize()  # Ensure GPU operations are completed
    end_time = datetime.now()
    return end_time - start_time
```

Результаты замеров для матриц разных размеров были занесены в csv-файл (**`benchmarking/results/performance_test_results`**):
| Matrix Size | Seed | Library | Time          |
|-------------|------|---------|---------------|
| 1000        | 0    | NumPy   | 0:00:00.177788 |
| 2000        | 0    | NumPy   | 0:00:00.470038 |
| 5000        | 0    | NumPy   | 0:00:00.539786 |
| 7000        | 0    | NumPy   | 0:00:01.251678 |
| 10000       | 0    | NumPy   | 0:00:03.188675 |
| 20000       | 0    | NumPy   | 0:00:21.959074 |
| 30000       | 0    | NumPy   | 0:02:50.786995 |
| 1000        | 0    | CuPy    | 0:00:00.151731 |
| 2000        | 0    | CuPy    | 0:00:00.175294 |
| 5000        | 0    | CuPy    | 0:00:00.608424 |
| 7000        | 0    | CuPy    | 0:00:01.332772 |
| 10000       | 0    | CuPy    | 0:00:03.463138 |
| 20000       | 0    | CuPy    | 0:00:25.985391 |
| 30000       | 0    | CuPy    | 0:07:04.415668 |
| 1000        | 0    | SciPy   | 0:00:00.047649 |
| 2000        | 0    | SciPy   | 0:00:00.114338 |
| 5000        | 0    | SciPy   | 0:00:00.803582 |
| 7000        | 0    | SciPy   | 0:00:01.831649 |
| 10000       | 0    | SciPy   | 0:00:04.654646 |
| 20000       | 0    | SciPy   | 0:00:46.583313 |
| 30000       | 0    | SciPy   | 0:03:18.754771 |
| 40000       | 0    | NumPy   | 0:06:52.514488 |
| 30000       | 0    | NumPy   | 0:02:34.619798 |
| 30000       | 0    | CuPy    | 0:07:02.292294 |
| 30000       | 0    | SciPy   | 0:03:00.613928 |
| 30000       | 1    | NumPy   | 0:02:36.106724 |
| 30000       | 1    | CuPy    | 0:07:04.609663 |
| 30000       | 1    | SciPy   | 0:03:02.858577 |

Отсюда видно, что использование библиотеки CuPy не дает ожидаемого прироста вычислений. Это удивило меня, и я занялся поиском причины. В частности меня интересовали статьи о сравнении функционала библиотек NumPy и CuPy в контексте матричных расчетов. Я натолкнулся на [эту статью](https://www.unum.cloud/blog/2022-01-26-cupy). Здесь помимо сравнений этих двух библиотек проводились сравнения нижележащих библиотек для NumPy. Результаты, приведенные в статье, свидетельствуют о том, что CuPy всё-же дает ощутимое преимущество в ряде матричных операций, включая умножение и вычисление корреляции Пирсона. Поэтому я решил провести свои тесты для операции умножения матрицы, чтобы убедиться, что все механизмы вычислений на графическом процессоре работают в соответствии ожиданиям. Для этого был создан файл **`numpy_cupy_multiply_test.py`**:
```python
from datetime import datetime

import numpy as np
import cupy as cp

np.random.seed(0)
cp.random.seed(0)

A_np = np.random.rand(30000, 30000)
B_np = np.random.rand(30000, 30000)

start = datetime.now()
C_np = np.dot(A_np, B_np)
print("Time taken (NumPy):", datetime.now() - start)

A_cp = cp.random.rand(30000, 30000)
B_cp = cp.random.rand(30000, 30000)

start = datetime.now()
C_cp = cp.dot(A_cp, B_cp)
cp.cuda.Stream.null.synchronize()
print("Time taken (CuPy):", datetime.now() - start)
```

Результаты:
```Markdown
20000
Time taken (NumPy): 0:02:07.271161
Time taken (CuPy): 0:01:15.681635

25000
Time taken (NumPy): 0:04:10.080259
Time taken (CuPy): 0:02:45.810154

30000
Time taken (NumPy): 0:07:42.397002
Time taken (CuPy): 0:07:14.698717
```

В результате, умножение матриц размером до 30000 выполнялось ожидаемо быстрее с использованием CuPy и GPU. Но при решении системы уравнений ощутимого прироста скорости расчетов не было ни на одном использованном размере матрицы. Единственный вывод, который я могу сделать из этих тестов - алгоритм, использованный при реализации cupy.linalg.solve не позволяет эффективно использовать высокопроизводительные ядра на GPU, а накладные расходы на передачу данных между CPU и GPU могут свести на нет преимущества использования GPU. Этого можно было ожидать, ведь решение систем уравнений включает более сложные операции, чем простое умножение матриц. Такие операции могут не всегда эффективно распараллеливаться на GPU.
В связи с вышеуказанными причинами, от использования CuPy в вычислении системы уравнений на соответствующем этапе метода конечных элементов пришлось отказаться.

## Вычисление с использованием различных алгоритмов, представленных в SciPy
Для начала напомним себе, какие результаты дала использованная нами функция `numpy.linalg.solve`:
| Step                                              | Time     |
|---------------------------------------------------|----------|
| Mesh creation time                                | < 1s     |
| Time taken to assemble global conductivity matrix | ~ 1s     |
| Time taken to apply boundary conditions           | < 1s     |
| Time taken to solve a system of equations         | ~ 1m 40s |
| Heat transfer visualization time                  | < 1s     |

Для тестирования был выбран ряд функций для вычисления систем уравнений. Все эти функции приспособлены для вычислений в условиях разреженных матриц. Разреженной называется матрица, в которой большая часть элементов (к примеру, больше 90%) является 0. Ввиду особенностей МКЭ матрицы в нем являются разреженными. Это связано с тем, что в каждой строке матрицы хранятся взаимодействия со всеми другими узлами сетки. Следовательно, большинство узлов взаимодействуют только с небольшим числом других узлов, что приводит к тому, что большинство элементов глобальной матрицы являются нулями. Для проверки этого воспользуемся следующим кодом и использованной ранее матрице:
```python
    density = np.count_nonzero(K_global) / K_global.size
    print(f"Matrix density: {density}")
```
Результат:
```Markdown
Matrix density: 0.0002441564049594879
```

SciPy предлагает следующие функции для решения систем уравнений в условиях разреженных матриц:
* sp.sparse.linalg.spsolve
* sp.sparse.lingalg.lsqr
* sp.sparse.lingalg.cg
* sp.sparse.lingalg.bicg
* sp.sparse.lingalg.bicgstab
* sp.sparse.lingalg.gmres
* sp.sparse.lingalg.minres

Для тестирования этих методов функция solve_fem_heat_transfer была модифицирована и приобрела следующий вид:
```python
def solve_fem_heat_transfer(node_coords, elements, k, fixed_nodes, fixed_temperatures, heat_sources,
                            solver_method='solve'):
    """
    Solves a finite element heat transfer problem.

    Parameters:
    node_coords (np.ndarray): Node coordinates (Nx2).
    elements (list of list of int): List of elements, each specified as a list of node indices.
    k (float): Thermal conductivity of the material.
    fixed_nodes (list of int): List of indices of fixed nodes.
    fixed_temperatures (list of float): List of temperatures for fixed nodes.
    heat_sources (np.ndarray): Vector of heat flows (N).
    solver_method (str): Method to solve the system of equations.

    Returns:
    np.ndarray: Vector of temperatures (N).
    """

    start_time = datetime.now()
    K_global = assemble_global_conductivity_matrix(elements, node_coords, k)
    print('Time taken to assemble global conductivity matrix: ', datetime.now() - start_time)

    F = np.array(heat_sources).flatten()

    start_time = datetime.now()
    K_global, F = apply_boundary_conditions(K_global, F, fixed_nodes, fixed_temperatures)
    print('Time taken to apply boundary conditions: ', datetime.now() - start_time)

    density = np.count_nonzero(K_global) / K_global.size
    print(f"Matrix density: {density}")

    # Solution of a system of equations
    start_time = datetime.now()
    if solver_method == 'solve':
        temperatures = np.linalg.solve(K_global, F)
    elif solver_method == 'spsolve':
        temperatures = sp.sparse.linalg.spsolve(K_global, F)
    elif solver_method == 'lsqr':
        temperatures, istop, itn, r1norm = sp.sparse.linalg.lsqr(K_global, F)[:4]
        print(f"Residual norm (r1norm) for LSQR: {r1norm}")
    elif solver_method == 'cg':
        temperatures, info = sp.sparse.linalg.cg(K_global, F)
        if info != 0:
            print(f"Residual norm for CG: {np.linalg.norm(K_global @ temperatures - F)}")
    elif solver_method == 'bicg':
        temperatures, info = sp.sparse.linalg.bicg(K_global, F)
        if info != 0:
            print(f"Residual norm for BiCG: {np.linalg.norm(K_global @ temperatures - F)}")
    elif solver_method == 'bicgstab':
        temperatures, info = sp.sparse.linalg.bicgstab(K_global, F)
        if info != 0:
            print(f"Residual norm for BiCGStab: {np.linalg.norm(K_global @ temperatures - F)}")
    elif solver_method == 'gmres':
        temperatures, info = sp.sparse.linalg.gmres(K_global, F)
        if info != 0:
            print(f"Residual norm for GMRES: {np.linalg.norm(K_global @ temperatures - F)}")
    elif solver_method == 'minres':
        temperatures, info = sp.sparse.linalg.minres(K_global, F)
        if info != 0:
            print(f"Residual norm for MINRES: {np.linalg.norm(K_global @ temperatures - F)}")
    else:
        raise ValueError(f"Unknown solver method: {solver_method}")

    print('Time taken to solve a system of equations: ', datetime.now() - start_time)

    return temperatures
```

Испытав различные методы, получены следующие результаты:
* np.linalg.solve
* * Прямой метод решения линейных систем на основе LU-разложения, эффективен для плотных матриц. Он подходит для небольших и средних задач, обеспечивая точный результат.
* * **Время выполнения:** 0:01:50
* * **Результат:** Корректный. Этот метод предназначен для работы с плотными матрицами, однако он показал себя достаточно эффективным и точным, несмотря на относительно высокое время выполнения.
* sp.sparse.linalg.spsolve
* * Специализированный метод для решения разреженных линейных систем на основе LU-разложения. Он использует оптимизированные алгоритмы, чтобы минимизировать время и ресурсы, необходимые для работы с разреженными матрицами.
* * **Время выполнения:** 0:00:05
* * **Результат:** Корректный. Это специализированный метод для разреженных матриц, что позволяет ему достигать высокой производительности и точности при решении системы уравнений в рамках МКЭ.
* sp.sparse.linalg.lsqr
* * Метод наименьших квадратов (LSQR) решает линейные системы путем минимизации нормы невязки. Он особенно эффективен для плохо обусловленных или разреженных систем.
* * **Время выполнения:** 0:02:07
* * **Результат:** Некорректный, слишком большая остаточная норма. Это может быть связано с тем, что метод не подходит для решения данной задачи, или с недостаточным числом итераций.
* sp.sparse.linalg.minres
* * Метод минимальных остаточных квадратов (MINRES) используется для решения симметричных линейных систем. Он находит решение путем минимизации нормы невязки, но может быть менее точен для задач, где матрицы плохо обусловлены или сильно разрежены.
* * **Время выполнения:** 0:00:01
* * **Результат:** Некорректный. Хотя метод продемонстрировал высокую скорость, полученный результат оказался неверным, что делает его непригодным для решения данной задачи.
* sp.sparse.linalg.cg
* * Метод сопряженных градиентов (CG) — это итерационный алгоритм, который эффективно решает большие, разреженные симметричные положительно определенные линейные системы. Однако для некорректно обусловленных систем его эффективность может сильно падать.
* * **Время выполнения:** 0:27:00
* * **Результат:** Корректный, но метод показал слишком долгую продолжительность выполнения, что делает его непрактичным для крупных систем уравнений.
* sp.sparse.linalg.bicg, sp.sparse.linalg.bicgstab, sp.sparse.linalg.gmres
* * Эти методы являются итерационными и предназначены для решения разреженных несимметричных линейных систем. Они минимизируют невязку и могут быть полезны в различных задачах, но для плохо обусловленных систем их производительность может быть низкой.
* * **Время выполнения:** Превышено (более часа)
* * **Результат:** Расчеты были прерваны из-за чрезмерной длительности выполнения. Эти методы не подходят для решения данной задачи в приемлемое время.

# Заключение
В рамках данного проекта были успешно реализованы задачи теплопроводности и деформации с использованием метода конечных элементов (МКЭ). Основное внимание уделялось построению и решению систем линейных уравнений, возникающих при использовании МКЭ для моделирования физических процессов.

В процессе работы была предпринята попытка использовать библиотеку CuPy для ускорения вычислений за счет задействования GPU. Хотя умножение матриц показало ожидаемое улучшение производительности на больших размерах, решение систем линейных уравнений не продемонстрировало значимого прироста скорости. Это связано с тем, что алгоритм, реализованный в `cupy.linalg.solve`, не позволяет эффективно использовать мощности GPU для задач решения систем уравнений, а накладные расходы на передачу данных между CPU и GPU сводят на нет любые преимущества. В результате, от использования CuPy на данном этапе МКЭ пришлось отказаться.

Для оптимизации решения систем уравнений были протестированы различные методы, предоставляемые библиотекой SciPy. Результаты тестирования показали, что наилучшие результаты как по скорости, так и по точности, были достигнуты с использованием метода `spsolve`, который является специализированным для разреженных матриц. Другие методы либо оказались слишком медленными, либо не смогли достичь необходимой точности, что делает их неприемлемыми для использования в задачах МКЭ.

Таким образом, для решения задач теплопроводности и деформации в рамках МКЭ была выбрана оптимальная стратегия, сочетающая в себе производительность и точность вычислений. В будущем возможно дальнейшее улучшение производительности и точности за счет использования более специализированных методов или алгоритмов, адаптированных к специфике задач МКЭ.