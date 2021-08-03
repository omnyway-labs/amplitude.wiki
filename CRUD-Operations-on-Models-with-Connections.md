## Notes
* Assumes one has done a require like
```
[amplitude.graphql :as gql]
```
  * `gql` is used as the namespace representing Amplitude graphql operations in the examples and references below

## Updates to connections in a model
### One to One connections
* The Model should have just the connection. Only needs an explicit matching id if it's being  used in an index.
* In the case of `Stream` in `VisxEvent` the model (some elements not shown as not relevant thus the `…`) would be like:
```
type VisxEvent
@model(subscriptions: null)
@key(
  name: "eventbyProfile",
  fields: ["profile_id", "createdAt"],
  queryField: "getEventsByProfile"
)
...
{
  id: ID!
  display_name: String!
...
  profile_id: String!
  profile: Profile @connection
  stream: Stream @connection
...
}
```
* `profile` shows an example where we have a `profile_id` but that is for the `@key` index, not for the connection
* There is no explicit `stream_id` as we just care about the connection
* For one-to-one, the  `id` of the `Stream` should be the same `id` as its parent `VisxEvent`
* Amplitude operations on a connection in a type is done with a snake’-case magic’ id made up of the connections name (`stream`) followed by `-id*`:

```
(gql/update! :visx-event
               {:input {:id event-id
                        :stream-id* event-id}
                :shape [:id]})

```

### Upserts of an item that is a connection
#### Using `gql/upsert!`
__NOTE: Not recommended at this time as Apps assume that the id's are the same for one-to-one connections and the current `upsert!` does not maintain that.__ 

Do not use `gql/upsert!` on a connection item if you want the connection id to be the same as the parent id. The create path will generate a unique id for the connection item. You could still use this if you are willing to not have the convention of the connection item having the same id as the parent and you explicitly set the `<item>-id*` in the parent to the newly created connection item.

#### Implement Upsert of a connection item thru its parent
For now, its best to implement a custom Upsert for your use case. 
* Test if  the connection exists or not in the parent item
* If the connection item does not already exist
  * Create the connection item using the parent's id as the id of the new connection item
* If the connection item does exist
  * Update the connection item
* Update the parent item connection

##### In the example below: 
* Parent item `:visx-event` with an id of `event-id` 
* Connection item `:stream`
* A Re-frame method `::stream-started` is called when there is an update to a `visx-event->stream` with a new state for the stream
  * Gets the instance of the `:visx-event` via `gql/get`
    * The `on-get` implements the upsert logic
      * If the visx-event has a stream, do the update
      * If the visx-event does not have a stream do a create
      * Both paths then call the `update-visx-event` with the new stream item
   * `update-visx-event` updates the `visx-event` parent with the id / data of the stream
```
(defn- update-visx-event [event-id stream]
  (gql/update! :visx-event
               {:input {:id event-id
                        :stream-id* event-id}
                :shape [:id]
                :on-update (fn [result]
                               (log/info ::update-visx-event-on-update {:result result}))}))

(defx ::stream-started
  (fn [{:keys [event-id state]}]
    (gql/get
     :visx-event
     {:input {:id event-id}
      :shape [[:stream [:has-stream-started]]]
      :on-get (fn [result]
                (let [stream (:stream result)]
                  (if stream
                    (gql/update!
                     :stream {:input {:id event-id
                                      :has-stream-started state}
                              :shape [:id :has-stream-started]
                              :on-update (fn [stream ]
                                           (log/info ::stream-started-on-update {:stream stream})
                                           (update-visx-event event-id stream))})
                    (gql/create!
                     :stream {:input {:id event-id
                                      :has-stream-started state}
                              :shape [:id :has-stream-started]
                              :on-create (fn [stream ]
                                           (log/info ::stream-started-on-create {:stream stream})
                                           (update-visx-event event-id stream))}))))})))

```