# Метод скінченних елементів (Finite Element Method, FEM)
Метод скінченних елементів (FEM) – це чисельний метод розв'язання задач інженерного аналізу та моделювання. Він широко використовується для розрахунку напруг, деформації, теплопередачі та інших фізичних явищ у складних геометріях і матеріалах. Основна ідея FEM полягає у розбитті складної області на простіші, кінцеві елементи, для яких можна легко сформулювати рівняння та рішення.
## Основні етапи методу скінченних елементів

### 1. Дискретизація області (розбиття на елементи)
На цьому етапі досліджувана область розбивається на безліч малих скінченних елементів, які можуть бути різних форм, таких як трикутні, квадратні, тетраедричні і т.д. У проекті використовуються трикутні елементи. Вузли розташовуються у вершинах елементів, і властивості елементів апроксимуються через функції цих вузлах. Розбиття на елементи дозволяє спростити складні геометрії та створити математичну модель, яка може бути оброблена за допомогою чисельних методів. Дискретизація є критичним етапом, оскільки якість сітки впливає на точність і стабільність рішення.

### 2. Формулювання елементних рівнянь
Після розбиття області на елементи для кожного елемента формулюються рівняння, що описують поведінку всередині елемента. Ці рівняння можуть містити матрицю теплопередачі, жорсткості або інші властивості в залежності від типу завдання. У проекті створюється елементна матриця (теплопередачи/жорсткості), яка обчислюється з урахуванням координат вузлів елементів. Формулювання елементних рівнянь дозволяє врахувати локальні фізичні характеристики та забезпечити точність моделювання лише на рівні окремих елементів. Ці рівняння є основою для подальшого об'єднання у глобальну систему рівнянь.

### 3. Складання глобальних матриць
Елементні матриці, отримані на попередньому етапі, об'єднуються у глобальні матриці для всієї області. Це глобальні системи рівнянь, які описують поведінку всієї області. У проекті створюється глобальна матриця (теплопередачі/жорсткості) шляхом поєднання елементних матриць маси всім елементів. Складання глобальних матриць є складним та ресурсомістким процесом, особливо для великих систем, і вимагає точної організації даних для забезпечення правильності розрахунків та симетричності матриці.

### 4. Застосування граничних умов
Після складання глобальної матриці необхідно визначити і застосувати граничні умови до глобальних рівнянь. Граничні умови можуть містити фіксовані значення (Діріхле) або задані потоки (Нейман). У нашому проекті граничні умови застосовуються до глобальної матриці жорсткості та матриці теплопередачі, а також вектора зовнішніх сил. Застосування граничних умов є критично важливим для отримання коректного рішення, оскільки вони визначають взаємодію системи із зовнішнім середовищем і фіксують змінні на межах досліджуваної області.

### 5. Розв'язання системи рівнянь
На цьому етапі вирішується система лінійних рівнянь, щоб знайти значення змінних, що цікавлять, у вузлах. У нашому проекті на початковому етапі використовується функція np.linalg.solve для вирішення системи рівнянь, що дозволяє знайти переміщення або інші значення, що цікавлять у вузлах. Рішення системи рівнянь є найбільш ресурсомістким етапом і часто вимагає використання спеціалізованих методів та алгоритмів для забезпечення чисельної стабільності та ефективності розрахунків. Тому на цій частині фокусується завдання оптимізації з використанням розрахунків на графічному процесорі.

### 6. Інтерпретація та візуалізація результатів
Отримані результати аналізу інтерпретуються та візуалізуються для зручності розуміння та подальшого використання. У проекті результати можна візуалізувати з допомогою функцій візуалізації, таких як matplotlib. Візуалізація дозволяє наочно уявити розподіл змінних, виявити потенційні аномалії та провести детальний аналіз поведінки системи. Це завершальний етап, який дозволяє оцінити правильність та адекватність отриманого рішення у контексті поставленого завдання.

# Розподіл часових та обчислювальних ресурсів для кожного етапу методу скінченних елементів
Тимчасові та обчислювальні ресурси, необхідні для кожного етапу методу скінченних елементів (FEM), залежать від складності завдання, розміру сітки, кількості вузлів та елементів, а також від алгоритмів і обчислювальних потужностей, що використовуються. Нижче наводиться приблизний розподіл ресурсів кожного етапу.

* Дискретизація області (розбиття на елементи)
* * **Час:** 5-10%
* * **Обчислювальні ресурси:** Низькі
* * **Опис:** Цей етап включає генерацію сітки, що зазвичай виконується один раз і вимагає відносно невеликого часу та обчислювальних ресурсів. Складність цього етапу залежить від геометрії області та необхідної точності.

* Формулювання елементних рівнянь
* * **Час:** 10-15%
* * **Обчислювальні ресурси:** Середні
* * **Опис:** Формування елементних матриць вимагає розрахунків для кожного елемента. Ці обчислення можуть бути паралелізовані, але для великих сіток цей етап може зайняти значний час.

* Складання глобальних матриць
* * **Час:** 10-20%
* * **Обчислювальні ресурси:** Високі
* * **Опис:** Складання глобальної матриці включає об'єднання всіх елементних матриць в одну велику матрицю. Цей процес потребує значних обчислювальних ресурсів та часу, особливо для великих завдань.

* Застосування граничних умов
* * **Час:** 5-10%
* * **Обчислювальні ресурси:** Низькі
* * **Опис:** Застосування граничних умов зазвичай виконується швидко, тому що це включає модифікацію окремих рядків і стовпців у глобальній матриці та векторі зовнішніх сил.

* Вирішення системи рівнянь
* * **Час:** 40-50%
* * **Обчислювальні ресурси:** Дуже високі
* * **Опис:** Рішення системи лінійних рівнянь є найбільш ресурсомістким етапом. Залежно від розміру задачі та методу вирішення (наприклад, прямі методи або ітераційні), цей етап може зайняти основну частину часу та вимагати значних обчислювальних ресурсів.

* Інтерпретація та візуалізація результатів
* * **Час:** 5-10%
* * **Обчислювальні ресурси:** Низькі
* * **Опис:** Аналіз та візуалізація результатів вимагають часу для обробки даних та створення графіків. Цей етап може змінюватись в залежності від складності візуалізації та обсягу даних.

Разом:
| Етап Орієнтовний час виконання | Орієнтовні обчислювальні ресурси |
|------------------------------------------|------ ----------------------|--------------------------- --------|
| Дискретизація області 5-10% | Низькі |
| Формулювання елементних рівнянь 10-15% Середні |
| Складання глобальних матриць 10-20% Високі |
| Застосування граничних умов 5-10% | Низькі |
| Рішення системи рівнянь 40-50% Дуже високий |
| Інтерпретація та візуалізація результатів | 5-10% | Низькі |

# Технічні параметри системи
Під час проведення розрахунків було використано ноутбук із такими параметрами:
* Процесор Intel Core i7-12650H
* Графічний процесор NVIDIA GeForce 4060 Laptop
* 32 гігабайти оперативної пам'яті

# Поетапна реалізація методу скінченних елементів (для моделювання теплопровідності)
## Дискретизація області (розбиття на елементи)
Для цього завдання було написано кілька функцій для різних цілей та завдань у чисельних методах.
### Регулярна трикутна сітка у прямокутній області
Трикутна сітка (з використанням прямокутників, розділених по діагоналі) проста в реалізації та підходить для областей із регулярними прямокутними межами. Вона зручна для початкових оцінок та швидкого попереднього моделювання, забезпечуючи легкість у обробці даних.
Функція, що створює створення сітки з регулярних трикутних елементів **`(src/fem/mesh/create_regular_triangular_mesh_in_rectangle)`**:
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
Функция выполняет 2 основные задачи: создание узлов сетки и создание элементов сетки.
Создание узлов сетки:
Используя **`np.linspace`**, создаются равномерно распределённые точки по осям x и y, далее С помощью `np.meshgrid` создаётся сетка из этих точек, после чего узлы объединяются в один массив, где каждая строка представляет координаты одного узла.
Создание элементов сетки:
Элементы создаются путём перебора всех узлов, кроме тех, что находятся на границах сетки. При этом каждый квадрат разбивается на два треугольника (или на два прямоугольных элемента, в зависимости от требований). Список элементов наполняется индексами узлов, составляющих каждый элемент.

Функция возвращает координаты узлов и собранные из них элементы в виде двух массивов `numpy.ndarray`. В целом, они пригодны для выведения в консоль и для демонстрационного вызова:
```python
node_coords, elements = create_regular_triangular_mesh_in_rectangle(0, 1, 0, 1, 5, 5)
```
будут иметь вид:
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

Для лучшего понимания применим визуализацию с использованием `matplotlib` (детальней про функции для визуализации смотри ниже):
![image](https://github.com/user-attachments/assets/60f7aa58-5dbb-4f4d-ad73-bcc247424a68)
_Узлы_

![image](https://github.com/user-attachments/assets/066f1aa7-6098-4936-aae1-1a4e2fef451e)
_Элементы_

### Случайная треугольная сетка
Случайная треугольная сетка полезна для задач, требующих статистического распределения точек или моделирования неровных областей. Она также помогает проверить устойчивость численных методов к различным распределениям точек.
Функция, выполняющая создание случайной сетки треугольных элементов в прямоугольной области **`(src/fem/mesh/create_random_triangular_mesh_in_rectangle)`**:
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

В этой функции генерируются точки в диапазоне [0, 1], после чего масштабируются, чтобы они лежали в области [x_min, x_max] x [y_min, y_max]. Далее используется `scipy.spatial.Delaunay` для создания триангуляции из сгенерированных точек. Delaunay триангуляция — это метод разбиения множества точек на треугольники таким образом, чтобы никакая точка не находилась внутри окружности, описанной вокруг какого-либо треугольника. Результатом является объект `Delaunay`, который содержит информацию о триангуляции. Узлы сетки — это координаты сгенерированных точек, а элементы сетки — это индексы точек, формирующие треугольники. `tri.simplices` возвращает массив индексов, где каждый треугольник представлен тремя индексами узлов. Возвращаемые узлы и элементы имеют вид, аналогичный таковым возвращаемым значениям у предыдущей функции. Пример визуализации созданной таким образом сетки:

![image](https://github.com/user-attachments/assets/31d62edb-d66c-4683-8f32-237c9ac37bc9)
_Узлы_

![image](https://github.com/user-attachments/assets/28b0a85b-cdc1-4f13-a217-5aef557f6231)
_Элементы_

### Случайная треугольная сетка в полигональной области
Не всегда область, которую необходимо разбить на конечные элементы, представляет собой прямоугольник. Поэтому была написана функция более широкого применения, которая может разбивать на треугольные элементы области, отличные от прямоугольных - для определения границ разбиваемой области в функцию передается список координат точек-вершин полигона. Функция, выполняющая создание случайной сетки треугольных элементов в полигональной области **`(src/fem/mesh/create_random_triangular_mesh_in_polygon)`**:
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

Вызов функции может выглядеть следующим образом:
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

Результаты визуализации:

![image](https://github.com/user-attachments/assets/6504a27c-2557-466f-9bb4-296a12d641fc)
_Узлы_

![image](https://github.com/user-attachments/assets/04d1c9d2-ea2b-4fd3-984e-ce45bb509265)
_Элементы_

### Адаптивная треугольная сетка в полигональной области
Проблема случайных сеток в том, что разбивание на элементы происходит неравномерно, и в результате рандомизации одни элементы создаются большими, а другие (в тех местах, где сгенерировалось больше точек) - маленькими. Один из вариантов для более равномерного распределения точек в области - выполнение адаптивного разбивания, при котором часть точек генерируется случайно, а остальные генерируются в местах, где их не хватает (выполняется локальное уточнение сетки). Это позволяет эффективно решать задачи с высоким требованием к детализации. Для этой задачи была создана функция **`(src/fem/mesh/create_adaptive_triangular_mesh_in_polygon)`**:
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
В данной функции генерируются случайные точки внутри прямоугольной области, охватывающей полигон. Из этих точек остаются только те, которые находятся внутри полигона, после чего к ним добавляются вершины самого полигона. После выполняется триангуляция Делоне для создания начальной сетки. После этого сетка уточняется при помощи функции `refine` в зависимости от критерия уточнения до тех пор, пока количество точек не удвоится относительно начального числа. В качестве критерия для уточнения предлагается использовать функцию `refinement_criteria`, которая для каждого элемента принимает решение о необходимости уточнения данного элемента, основываясь на длине стороны этого элемента. При необходимости уточнения в список точек добавляется центроид текущего элемента.

Пример использования этой функции:
```python
    # Coordinates of the vertices of a pentagon (non-standard shape)
    vertices = np.array([(0, 0), (2, 1), (1, 3), (0.5, 2), (1, 1)])

    initial_num_points = 15

    nodes, elements = create_adaptive_triangular_mesh_in_polygon(vertices, initial_num_points,
                                                                 refinement_criteria)
    plot_mesh(nodes, elements, title="Adaptive Triangular Mesh in Polygon")

```

Результаты визуализации:
![image](https://github.com/user-attachments/assets/bf27cc1d-ee9d-47a2-bb23-d0965ef277d3)

## Визуализация результатов разбивания области на элементы
Для визуализации сетки элементов, которая была создана на предыдущем этапе, были созданы 2 функции. Они обе позволяют увидеть, как именно область делится на элементы, при этом первая функция **`(src/fem/mesh/plot_mesh)`** акцентирует внимание на размещении узлов (имеется их нумерация для удобства), в то время как вторая **`(src/fem/mesh/plot_elements)`** позволяет увидеть сами элементы с нумерацией. Сами функции:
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

## Вычисление элементных матриц проводимости и сборка глобальной матрицы проводимости
Следующий этап в методе конечных элементов различен в зависимости от того, что требуется моделировать. Для начала используем МКЕ для моделирование теплопередачи в однородном твердом теле в двух измерениях. Для этого понадобится для каждого элемента создать элементную матрицу проводимости и затем собрать из них глобальную матрицу проводимости.

Элементная матрица проводимости $k_{e}$ представляет собой матрицу, которая описывает тепловое поведение внутри одного конечного элемента, обычно треугольного в двумерном случае. Она основана на теплопроводных свойствах материала и геометрии элемента. Для вычисления элементной матрицы проводимости необходимо выполнить следующие шаги:
* Для вычисления используются координаты узлов элемента для определения его геометрии.
* Вычисляется площадь треугольного элемента.
* Составляется матрица $\mathbf{B}$, которая используется для преобразования локальных координат в глобальные.
* Элементная матрица проводимости вычисляется как $\\mathbf{k}_e = k \\cdot A \\cdot (\\mathbf{B}^T \\cdot \\mathbf{B})$, где $k$ - коэффициент теплопроводности, $A$ - площадь элемента, $\\mathbf{B}$ - матрица градиентов.

Для создания элементной матрицы проводимости была написана следующая функция **`(src/fem/conductivity/conductivity_matrix/element_conductivity_matrix)`**:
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

Основные шаги в данной функции:
* Извлечь координаты узлов треугольного элемента.
* Вычислить площадь элемента с использованием детерминанта матрицы, составленной из координат узлов.
* Создает матрицу $\\mathbf{B}$ которая используется для теплопередачи.
* Вычислить элементную матрицу проводимости $k_{e}$ с использованием коэффициента теплопроводности $k$ и площади элемента $\\mathbf{A}$.

Глобальная матрица проводимости ($\\mathbf{K}$) представляет собой матрицу, которая объединяет теплопроводные свойства всех конечных элементов в одну систему, описывающую тепловое поведение всей модели.
Сборка глобальной матрицы проводимости проводится следующим образом. Начинаем с пустой матрицы размером $\\mathbf{N}\\mathbf{x}\\mathbf{N}$, где $\\mathbf{N}$ количество узлов в модели. Для каждого конечного элемента вычисляется его элементная матрица проводимости $k_{e}$. Значения из этой матрицы добавляются в соответствующие позиции глобальной матрицы проводимости $\\mathbf{K}$. При этом в процессе сборки используются индексы узлов, чтобы правильно разместить значения из элементной матрицы в глобальной матрице.

Для создания глобальной матрицы проводимости была написана следующая функция **`(src/fem/conductivity/conductivity_matrix/assemble_global_conductivity_matrix)`**:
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

Пример использования этой функции:
```python
node_coords = np.array([[0, 0], [1, 0], [1, 1], [0, 1]])
    elements = [[0, 1, 2], [0, 2, 3]]
    k = 1.0
    K_global = assemble_global_conductivity_matrix(elements, node_coords, k)
    print(K_global)
```

Результат:
```Markdown
[[ 1.  -0.5  0.  -0.5]
 [-0.5  1.  -0.5  0. ]
 [ 0.  -0.5  1.  -0.5]
 [-0.5  0.  -0.5  1. ]]
```

## Применение граничных условий
Следующий шаг - применение граничных условий к созданной нами глобальной матрице проводимости. Этот механизм обеспечит возможность задания стартовых значений, в нашем случае - фиксированных температур на определенных узлах сетки. Алгоритм применения граничных условий прост:
Для каждого фиксированного узла все элементы строки и столбца в глобальной матрице проводимости $\\mathbf{K}$ соответствующие данному узлу, устанавливаются в ноль. При этом диагональный элемент матрицы проводимости, соответствующий данному узлу, устанавливается в единицу. Кроме того, значение вектора правых частей $\\mathbf{F}$ для данного узла устанавливается равным соответствующей фиксированной температуре.

Функция, реализующая этот механизм **`(src/fem/conductivity/boundary_conditions/apply_boundary_conditions)`**:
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

Пример использования этой функции:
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

Результат:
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

## Решение системы уравнений
Теперь, объединим написанные ранее функции для получения системы уравнений, после чего решим её. Для выполнения этих задач была написана функция **`(src/fem/conductivity/solve_fem/solve_fem_heat_transfer)`**:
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

В этой функции выполняется сборка глобальной матрицы проводимости, после чего применяются граничные условия, затем функция решает систему линейных уравнений для нахождения температур в узлах сетки, используя `np.linalg.solve`.
Пример использования функции:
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

Результат:
```Markdown
Temperatures in nodes:
 [100.          27.01048951  19.01223776 100.          27.01048951
  44.51486014  24.51923077  15.60314685  19.01223776  24.51923077
  18.94667832  13.37412587   0.          15.60314685  13.37412587
   0.        ]
```

## Визуализация результатов вычислений
Результирующие значения (в данном случае температуры) были вычислены, теперь осталось лишь изобразить их в удобном виде. Для этого был использован модуль `matplotlib`. Функция, выполняющая отображение результатов в графическом виде **`(src/fem/conductivity/solve_fem/solve_fem_heat_transfer)`**:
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

Пример использования всех вышеупомянутых функций и визуализации результатов:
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

# Реализация МКЭ для моделирования деформации
По аналогии с матрицей теплопроводности и функциями для дальнейшей работы с ней напишем функции для матрицы жесткости. Принцип работы функций при постройке и дальнейшей обработке матриц остается тот-же, с поправкой на использование других физических величин и, соответственно, других формул. Для просмотра всех описанных функций можете перейти в каталог **`src/fem/stifness`**. Здесь же будут представлены лишь прототипы этих функций, указывающие на параметры и возвращаемое значение. Функции для построения матрицы жесткости:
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

Функция применения граничных условий:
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

Функция для решения системы уравнений:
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

Функция визуализации результатов МКЕ:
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

Пример использования и результаты:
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