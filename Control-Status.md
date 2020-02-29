# Control Status

Often in client-side web development, the need arises in which distinct libraries with distinct event systems will have to be incorporated. In a React application, ideally, the state remains the source of truth while the other library follows the state of the main React application. 

This coordination involves a kind of reporting of the status of the secondary app as well as a way for the React state to control the secondary application. In the case of React hooks, these tasks can be achieved with two custom React hooks. A **Status** state that represents the status of the application and **Control** state, that offers the ability to control the application. 

### Secondary applications 

* controlled with control state and report their status with status methods. 
* do not have access to Control methods.

### Control components

* uses the Control hook methods, in addition to the Status hook state.


![xx](https://raw.githubusercontent.com/JoseHerminioCollas/map-lab/master/status-control-pattern.svg)


### Control goes from Control Components to Secondary Applications

### Following are two examples of using the custom hooks:

### useStatus
```
  const [subAppStatus, subAppStatusActions] = useSubAppStatus({
    center: [0, 0],
    zoomLevel: 12,
    viewPortRadius: 50000,
  })
```

### useControl
```
  const [subAppControl, subAppActions] = useSubAppControl({
    moveCenterTo: initLatLng,
    moveMarkerTo: initLatLng,
    itemFocusId: null,
  })
```

# useStatus Definition

```
function useSubAppStatus({ initValue }) {
  const [status, setStatus] = useState({ a: initValue })
  const mapStatusActions = {
    center: aStatus => {
      setMapStatus(status => Object.assign({}, status, {
        a: aStatus,
      }))
    },
  }
  return [status, statusActions]
}


```

# useControl Definition

```
function useMapControl(initConfig = {
  moveCenterTo: [0, 0],
}) {
  const [mapControl, setMapControl] = useState(initConfig)
  const actions = {
    setMoveCenterBy: moveOffset => (
    setMoveCenterTo: centerTo => (
      setMapControl(c => Object.assign({}, c, {
        moveCenterTo: centerTo,
      }))
    ),

  return [mapControl, actions]
}
```