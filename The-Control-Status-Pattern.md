# The Control Status Pattern

Often in client-side web development, the need arises in which distinct libraries with distinct event systems will have to be incorporated. Ideally, the application has a primary source of truth, while the other libraries follow the main application. 

Coordination of the various parts of an application involves functionality to control secondary applications, the reporting of the status of those secondary applications, and a way to reconcile status with what is controlled.

## The Control Status Pattern with React Hooks

In the case of React hooks, these tasks can be achieved with two custom React hooks. A **Status** state that represents the status of the application and **Control** state, that offers the ability to control secondary applications. Components are characterized by how they have access to the state. Components are either Control or Controlled components.

### Control components

* uses the control state to control

### Controlled / Secondary components

* controlled with the control state  
* report their status 
* do not have access to control methods.

 Reconciliation between what is being reported and the existing state of the application can be considered a side effect and reconciled with useEffect.

### Following is an example of using the custom hooks:

```
const initState = { center: [0, 0], zoom: 12 }
const statusReducer = ( state, action ) => {
  switch(action.type) P{
}
const [ status, statusDispatcher ] = useReducer(statusReducer, initState)
```
```
  const [subAppControl, subAppControlActions] = useSubAppControl({
    moveCenterTo: initLatLng,
  })
```

### useStatus Definition

```
function useSubAppStatus({ initValue }) {
  const [subMapstatus, setSubAppStatus] = useState({ a: initValue })
  const subAppStatusActions = {
    center: aStatus => {
      setSubAppStatus(status => Object.assign({}, status, {
        a: aStatus,
      }))
    },
  }
  return [subMapstatus, setSubAppStatus]
}


```

### useControl Definition

```
function useSubAppControl(initConfig = {
  moveCenterTo: [0, 0],
}) {
  const [subAppControl, setSubAppControl] = useState(initConfig)
  const SubAppControlActions = {
    setMoveCenterTo: centerTo => (
      setSubAppControl(c => Object.assign({}, c, {
        moveCenterTo: centerTo,
      }))
    )

  return [SubAppControl, SubAppControlActions]
}
```