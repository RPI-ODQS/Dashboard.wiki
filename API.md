# API

## Basic Operations

### /login (post)

```javascript
req: {
  username: string,
  password: string
}
res: {
  status: string,
  isAdmin: boolean
}
```

## Ask for Data from the Server

### /buildings (get)

```javascript
req: {
  username: string,
  password: string,
  buildingList: []
}
res: {
  buildings: [
    {
      id: number,
      name: string
    }
  ]
}
```

### /msc (get)

```javascript
req: {
  buildingId: number
}
res: {
  // TODO: Fill this part according to the data table
}
```

### /opi (get)

```javascript
req: {
  buildingId: number
}
res: {
  // TODO: Fill this part according to the data table
}
```

### /sos/header (get)
```javascript
req: {
  buildingId: number
}
res: {
  headers: []
}
```

### /sos/header (post)
```javascript
req: {
  buildingId: number
  headers：[
    {id : number， name : string}，
    ……
  ]
}
res: {
  status : string
}
```


### /sos/data (get)
```javascript
req: {
  buildingId: number,
  timeFrom: string,  // format: "yyyy-mm-dd-hh"
  timeTo: string     // Note that both sides of this range are included.
}
res: {
  step: number,      // the number of hours
  temperature: {
    sensorId: {
      sensorName: string,
      data: []
    }
  },
  flow: {
    ...
  },
  pressure: {
    ...
  },
  current: {
    ...
  }
}
```

### /sos/csv (get)

```javascript
req: {
  buildingId: number,
  sensorsIds: {
    temperature: [],
    flow: [],
    pressure: [],
    current: []
  },
  timeFrom: string,
  timeTo: string
}
res: {
  link: string
}
```

## Update Data in DB

### /update/sos(post)
```javascript
req: {
  buildingId: number,

}
res: {
  status: string
}
```

### /buildings (put) 

```javascript
req: {

}
```

## User Management

### /user (get)

```javascript
req: {
  username: string,
  password: string,
  conditions: string,  // if this field remains null or empty, response all users
}
res: {
  users: []
}
```

### /update/user (post) 
```javascript
req: {
  userId: number,
  newUsername: string,
  newPassword: string,
  newBuildingList: []
}
```

### /user (delete)

```javascript
req: {
  userId: number
}
res: {
  status: string
}
```

### /user (put)

```javascript
req: {
  username: string,
  password: string,
  buildingList: []
}
```

### /picture (GET)
```javascript
req: {
  buildingId: number,
  timeTo: 0000-00-00 00:00:00,
  timeFrom: 0000-00-00 00:00:00
}
res: {
  url: []
}
```
### /command (POST)
```javascript
req: {
  buildingId: number,
  type: number,
  parameterVar1: Float,
  parameterVar2: Float,
  time: 0000-00-00 00:00:00
}
```
### /command (GET)
```javascript
req: {
  buildingId: number,
}
res: {
  command: [  
    {
      buildingId: number, // 这个不知道要不要
      commandId: number,
      type: number,
      parameterVar1: Float,
      parameterVar2: Float,
      time: string ("0000-00-00 00:00:00")
      actionTime: string ("0000-00-00 00:00:00"): or null
      status: number
    }
  ]
}
```