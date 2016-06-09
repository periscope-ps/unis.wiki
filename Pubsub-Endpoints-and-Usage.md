# UNIS Pubsub Basics

UNIS exposes a subscription endpoint that allows clients to be notified - through a websocket - when a new resource has been added to UNIS.  This functionality includes categorical filtering as well as attribute based filtering.  In addition, multiple subscriptions can be established using the same websocket.


### Recommended Client Implementation

Basic Javascript websockets work out of the box for connecting to the pubsub interface.  When using Python, the tornado websocket package is compatible as-is as well.


### Available Endpoints

The basic form of a subscription request is as written below.

    ws://{host}:{port}/subscribe/{resourceType}/{resourceId}

The `host` and `port` refer to the target UNIS instance.  These two are the only mandatory arguments.  

`resourceType` is the type of resource - in general - that the subscription will look for.  This is the roughest granularity of filtering available to the pubsub mechanism.  
**Important:** Every subscription must include a resourceType of some kind to allow the publications to uniquely identify subscriptions.  When constructing the url, this argument is optional, but if not provided, must be provided later (more on this in the **Multiple Subscriptions** section).

`resourceId` can be included if the publications on a specific resource are desired.  This is most useful when using the `data/{metadataId}` path, which gives you data from the sensor enumerated by `metadataId`.


# Filtering

The subscription endpoint offers attribute based filtering to complement the categorical filtering from `resourceType` and `resourceId`.  Subscriptions can be further filtered by adding a `query` argument to the url as:

    ws://{host}:{port}/subscribe/{resourceType}/{resourceId}?query={query}

The `query` should be a well-formated JSON string that matches pairs to values.  That is, in order to subscribe to all new ibp services, the following could be used.

    ws://{host}:{port}/subscribe/services?query='{ "serviceType": "ibp_server" }'

In addition, the fields returned can be enumerated with the `fields` attribute.  If only specific parts of the data are of interest, this attribute can be useful to reduce the extra data transferred.  For instance, the following will return only the references and names to all new and updated exnodes.

    ws://{host}:{port}/subscribe/exnodes?fields='selfRef,name'


### Additional Filtering Options

By setting the value of a query field to an object instead of a simple value, more complex filters can be created.  For example, in order to create a filter that subscribes to metadata with an id greater than 100,
the following url can be used.

    ws://{host}:{port}/subscribe/metadata?query='{ "id": { "gt": 100 } }'

Below are the possible filtering conditions:

| Filter | Description | Example |
|---|---|---|
| gt | Property is greater than the provided value | { "id": { "gt": 100 } } |
| gte | Property is greater than or equal to the provided value | { "id": { "gte": 100 } } |
| lt | Property is less than the provided value | { "id": { "lt": 100 } } |
| lte | Property is less than or equal to the provided value | { "id": { "lte": 100 } } |
| equal | Property is equal to the provided value | { "id": { "equal": 100 } }
| reg | Property matches the given regular expression [As the python re module] | { "name": { "reg": ".tar.gz" } }
| in | Property is in an array provided as the value. | { "name": { "in": [ "test1.txt", "test2.txt" ] } }


# Available Endpoints

The following are all of the basic endpoints available for subscription. **Note:** These are a list of `resourceType`s that will result in proper subscriptions.  These are meant to be appended to the full url string, and use in the `resourceType` field when adding multiple subscriptions.  Not included is the minimal `/subscribe` path that results in a NoOp that only opens a websocket with no associated subscription.

| resourceType |
|---|
| links |
| ports |
| nodes |
| services |
| paths |
| networks |
| domains |
| topologies |
| metadata |
| data |
| measurements |
| exnodes |
| extents |


# Publications

Publications are transmitted as a JSON string with the fields as listed below.

| Field | Description |
| ----- | ----------- |
| headers | Header information about the contents of the data |
| data   | The raw JSON object that was created or modified. |

| Header | Description |
| ------ | ----------- |
| action | The HTTP verb that created the change in the data, one of POST, PUT, or DELETE |

# Multiple Subscriptions

Once a websocket has been created and opened, new subscriptions can be added to the same websocket by submitting a well-formated JSON request as a message on the websocket upstream to UNIS.  This is accomplished in different way depending on the websocket implementation, but generally is accomplished with a `websocket.send(message)` function.  These new subscriptions can accomplish all of the functions listed above, but are formatted as a single JSON object.

This JSON has three attributes, `resourceType`, `query`, and `fields` which correspond directly to their counterparts above - a filter on a single `id` can be accomplished with the `query` attribute (the `/{resourceId}` argument above is shorthand for 

    'query': { 'id': {resourceId} }

A well-formated query to subscribe to the name of an exnode with a specific id - therefore - would look like the following.

    { 'query': { 'id': {resourceId} },
      'resourceType': 'exnodes',
      'fields': 'name' }

Again, the `resourceType` attribute is **required** and cannot be left out.