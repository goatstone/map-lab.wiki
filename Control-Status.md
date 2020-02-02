# Control Status

Often in client-side web development, the need arises in which distinct libraries with distinct event systems will have to be incorporated. In a React application, ideally, the state remains the source of truth while the other library follows the state of the main React application. 

This coordination involves a kind of reporting of the status of the secondary app as well as a way for the React state to control the secondary application. In the case of React hooks, these tasks can be taken achieved with two custom React hooks.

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

