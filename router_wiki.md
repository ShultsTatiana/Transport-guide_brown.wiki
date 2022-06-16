Подключает `graph.h` <br/>
Все "содержимое" файла также входит в пространство имен `Graph` <br/>
# Пространство имен Graph
## Шаблонный класс Router<Weight>
> `using Graph = DirectedWeightedGraph<Weight>` - как граф использовать структуру DirectedWeightedGraph <br/>
> `using RouteId = uint64_t` - индекс маршрута беззнаковый, целый, 64битный <br/>
> `using RoutesInternalData = vector<vector<optional<RouteInternalData>>>` - _вершина-->инцидентные вершины-->долго ли до них ехать_ <br/>
> `using ExpandedRoute = vector<EdgeId>` - _разряженный маршрут_<br/>
### Данные класса
>>  `RoutesInternalData routes_internal_data_` -  <br/>
>>  `mutable RouteId next_route_id_ = 0` - <br/>
>>  `mutable unordered_map<RouteId, ExpandedRoute> expanded_routes_cache_` - <br/>
>>  [mutable](https://habr.com/ru/company/infopulse/blog/341264/) <br/>

### Структура RouteInfo - информация о маршруте
> `RouteId id` - индекс маршрута <br/>
> `Weight weight` - вес маршрута - _время проезда по маршруту_ <br/>
> `size_t edge_count` - количество ребер маршрута - _количество перегонов_ <br/>
### Структура RouteInternalData - информация о маршруте
> `Weight weight` - промежуточный вес (_время_) маршрута <br/>
> `optional<EdgeId> prev_edge` - предыдущая вершина (_остановка_) маршрута <br/>

### Конструктор принимающий `Graph` 
### Метод BuildRoute
### Метод GetRouteEdge
### Метод ReleaseRoute

### Метод InitializeRoutesInternalData
### Метод RelaxRoute
### Метод RelaxRoutesInternalDataThroughVertex 



