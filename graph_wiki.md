# Шаблонный класс Range<IT>
> Хранит два итератора типа It `begin_` и `end_` <br/>
> [using ValueType = typename std::iterator_traits<It>::value_type](https://en.cppreference.com/w/cpp/iterator/iterator_traits); <br/>
* Конструктор класса принимает итераторы начала `begin` и конца `end` диапазона, инициализирует ими собственные итераторы.
* Доступ к итераторам начала и конца диапазона производится через константные публичные методы `It begin()` и `It end()`
# Пространство имен Graph 
> `VertexId` - индекс вершины - типа size_t; <br/>
> `EdgeId`   - индекс ребра - типа size_t; <br/>
Содержит два шаблонных класса: структуру **Ребро** `Edge` и класс **Взвешенный ориентированный граф** `DirectedWeightedGraph`  <br/>
## Шаблонный структура Ребро - Edge<Weight>
> `VertexId from` - индекс вершины из которой исходит ребро <br/>
> `VertexId to` - индекс вершины куда приходит ребро <br/>
> `Weight weight` - "вес" ребра (может быть стрктурой) <br/>
## Шаблонный класс Взвешенный ориентированный граф - DirectedWeightedGraph<Weight>
В этом графе могут встречаться циклы и он может быть несвязным
> `vector<Edge<Weight>> edges_` - вектор ребер - каждое ребро имеет индекс соответствующий индексу ребра в векторе в момент его добавления <br/>
> `vector<IncidenceList> incidence_lists_` - матрица смежности вершин  <br/>
> > `IncidenceList = std::vector<EdgeId>` - вектор индексов рёбер - список смежности - те в нем будут храниться все ребра исходящие из некоторой вершины <br/>
> > `IncidentEdgesRange = Range<typename IncidenceList::const_iterator>` - экземпляр класса Range типа константный_итератор_вектора_ребер <br/>
* Конструктор класса принимает количество вершин `vertex_count` - это будет число остановок <br/>
Инициализирует `incidence_lists_` - теперь это вектор заполненный пустыми векторами по количеству всех вершин графа <br/>
* Публичные методы класса позволяют добавить новое ребро `AddEdge`, получить количество вершин в графе `GetVertexCount` и ребер `GetEdgeCount` в графе, получить содержимое ребра по его индексу `GetEdge` и список ребер инцидентных запрашиваемой вершине `GetIncidentEdges`. <br/>
### Метод `EdgeId AddEdge(const Edge<Weight>& edge)` - добавляет новое ребро в граф
1. Ребро добавляется в конец `edges_`, `EdgeId` ребра становится его индекс в `edges_`.
2. К списку смежности соответствующей вершины в `incidence_lists_`, из которой исходит ребро edge (`edge.from`), чей номер `VertexId = edge.from` соответствует индексу в векторе `incidence_lists_`, добавляется `EdgeId` ребра `edge`.
3. Возвращается индекс `EdgeId` ребра `edge`.
### Метод `size_t GetVertexCount() const` - получить количество вершин графа
возвращает размер `incidence_lists_`
### Метод `size_t GetEdgeCount() const` - получить количество ребер графа
возвращает размер `edges_`
### Метод `const Edge<Weight>& GetEdge(EdgeId edge_id) const` - получить ребро по его индексу 
возвращает ссылку на ребро из массива ребер по edge_id => `edges_[edge_id]`
### Метод `IncidentEdgesRange GetIncidentEdges(VertexId vertex) const` - получить Range на список смежности вершины по её индексу
1. По индексу вершины получает ссылку на вектор со списком смежности вершины - `const auto& edges = incidence_lists_[vertex]`
2. Возвращает диапазон Range ребер инцидентных данной вершине - `return {std::begin(edges), std::end(edges)}` 