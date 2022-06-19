Подключает `graph.h` <br/>
Все "содержимое" файла также входит в пространство имен `Graph` <br/>
# Пространство имен Graph
## Шаблонный класс Router<Weight>
>>  `using Graph = DirectedWeightedGraph<Weight>` - как граф использовать структуру DirectedWeightedGraph <br/>
>>  `using RouteId = uint64_t` - индекс маршрута беззнаковый, целый, 64битный <br/>
>> `using RoutesInternalData = vector<vector<optional<RouteInternalData>>>` - _вершина-->инцидентные вершины-->долго ли до них ехать_ <br/>
>> `using ExpandedRoute = vector<EdgeId>` - _разряженный маршрут_<br/>
### Данные класса
> `const Graph& graph_` - ссылка на рабочий граф - в нем лежат вершины (остановки) и ребра (автобусы) - НЕ меняется <br/>
> `RoutesInternalData routes_internal_data_` - вектор размером с количество вершин графа, в каждой вершине которого лежит вектор размером с количество вершин графа с nullopt структур RouteInternalData (там будет проверяться кратчайший маршрут по весу и наличию предыдущей вершины) <br/>
> `mutable RouteId next_route_id_ = 0` - <br/>
> `mutable unordered_map<RouteId, ExpandedRoute> expanded_routes_cache_` - <br/>
> [mutable](https://habr.com/ru/company/infopulse/blog/341264/) <br/>

### Структура RouteInfo - информация о маршруте
> `RouteId id` - индекс маршрута <br/>
> `Weight weight` - вес маршрута - _время проезда по маршруту_ <br/>
> `size_t edge_count` - количество ребер маршрута - _количество перегонов_ <br/>
### Структура RouteInternalData - информация о маршруте
> `Weight weight` - промежуточный вес (_время_) маршрута <br/>
> `optional<EdgeId> prev_edge` - предыдущая вершина (_остановка_) маршрута <br/>

***

## Публичные методы класса
### Конструктор принимающий `Graph` 
1. Инициализирует `graph_` константной ссылкой на рабочий граф
2. Инициализирует `routes_internal_data_` - по количеству вершин графа строит матрицу расстояний размера вершины*вершины
3. Вызывает метод `InitializeRoutesInternalData`, заполняющий матрицу маршрутов routes_internal_data_ (в т.ч. проверяя короткие пути) по графу
4. Читает количество вершин графа `vertex_count = graph.GetVertexCount()`
5. Проходит циклом по всем вершинам `vertex_through из vertex_count `
>   Вызывает `RelaxRoutesInternalDataThroughVertex(vertex_count, vertex_through)` - устанавливает в матрице `routes_internal_data_` пути наименьшего веса 
### Метод BuildRoute
1. Принимает вершины из которых нужно построить маршрут (`VertexId from, VertexId to`)
2. Получает маршрут от from к to `route_internal_data = routes_internal_data_[from][to]`
> 3. Если маршрута нет - вернет `nullopt`
4. Читает вес маршрута `weight = route_internal_data->weight`
5. Создает вектор ребер маршрута `vector<EdgeId> edges`
6. Проходит циклом по предыдущим путям-ребрам маршрута пока таковые имеются (`optional<EdgeId> edge_id = route_internal_data->prev_edge`), а следующий путь ищится как путь из from к предыдущему пути текущего ребра графа вершины from (`edge_id = routes_internal_data_[from][graph_.GetEdge(*edge_id).from]->prev_edge`)
> Ребро добавляется к edges (`edges.push_back(*edge_id)`)
7. Пути в edges разварачиваются (`reverse(begin(edges), end(edges))`)
8. Переменная индексов маршрутов `next_route_id_` увеличивается на единицу, а её предыдущее значение присваивается номеру текущего маршрута (`const RouteId route_id = next_route_id_++`)
9. Считывается количество ребер-перегонов в маршруте (`const size_t route_edge_count = edges.size()`)
10. Текущий номер маршрута и сам маршрут сохраняется в словарь `expanded_routes_cache_` (`expanded_routes_cache_[route_id] = std::move(edges)`)
11. Значение номера маршрута, его вес и количества перегонов возвращаются как `RouteInfo{route_id, weight, route_edge_count}`
### Метод GetRouteEdge
1. Принимает номер маршрута и индекс ребра (`RouteId route_id`, `size_t edge_idx`)
2. Возвращает (при наличии) вектор пути по маршруту route_id (`expanded_routes_cache_.at(route_id)[edge_idx]`)
### Метод ReleaseRoute
1. Принимает номер маршрута (`RouteId route_id`) 
2. Удаляет из кэша маршрутов данный маршрут (`expanded_routes_cache_.erase(route_id)`)

***

## Приватные методы класса
### Метод InitializeRoutesInternalData
1. Принимает ссылку на граф, которым будем инициализировать маршруты
2. Читает количество вершин графа
3. Проходит циклом по всем вершинам графа
> 1) Заполняется диагональ матрицы - routes_internal_data_[vertex][vertex] = RouteInternalData{0, std::nullopt}
> 2) Проходится циклом по каждому исходящему из вершины `vertex` ребру `edge_id` в (`graph.GetIncidentEdges(vertex)`)
> > a) Получает ссылку на текущее ребро `edge = graph.GetEdge(edge_id)` <br/>
> > b) Проверяет вес ребра на то, что он больше нуля `assert(edge.weight >= 0)` <br/>
> > c) Получает ссылку `route_internal_data` на маршрут vertex->edge.to из матрицы маршрутов `routes_internal_data_[vertex][edge.to]` <br/>
> > d) Если `route_internal_data == nullopt` или текущий вес маршрута больше веса ребра графа `route_internal_data->weight > edge.weight` <br/>
> > > Данные маршрута обновляются `route_internal_data = RouteInternalData{edge.weight, edge_id}`
### Метод RelaxRoute
1. Принимает вершины `vertex_from` и `vertex_to`, пути из вершины vertex_from `route_from` и в вершину vertex_to `route_to`
2. Считывает путь от `vertex_from` до `vertex_to` (`route_relaxing = routes_internal_data_[vertex_from][vertex_to]`)
3. Считает вес возможного пути от from к to (`candidate_weight = route_from.weight + route_to.weight`)
4. Если пути из from к to НЕТ (`!route_relaxing `) или возможный путь легче текущего (`candidate_weight < route_relaxing->weight`)
> Обновляет путь от from к to: если в пути route_to была предыдущая вершина - то в пути как предыдущее ставим её, если нет - то предыдущую вершину route_from        
    `route_relaxing = { candidate_weight, route_to.prev_edge ? route_to.prev_edge : route_from.prev_edge };`
### Метод RelaxRoutesInternalDataThroughVertex 
1. Принимает количество вершин по которому надо пройти `vertex_count` и вершину через которую надо пройти `vertex_through`
2. Проходит циклом по всем вершинам (`VertexId vertex_from = 0`)
> 1) Если есть путь от `vertex_from` до `vertex_through` (`const auto& route_from = routes_internal_data_[vertex_from][vertex_through]`)
> > a) Проходим циклом по всем вершинам (`VertexId vertex_to = 0`) <br/>
> > > - Если путь от `vertex_through` до `vertex_to` существует (`const auto& route_to = routes_internal_data_[vertex_through][vertex_to]`) {
> > > > Вызывается `RelaxRoute(vertex_from, vertex_to, *route_from, *route_to)`, который устанавливает наименьший вес пути от from к to




