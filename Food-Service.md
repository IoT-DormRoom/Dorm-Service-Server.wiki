# Schema

``` javascript
module.exports.model = {                                                        
    name: {                                                                     
        type: 'string',                                                         
        required: true                                                          
    },                                                                          
    quantity: {                                                                 
        type: 'number',                                                         
        required: true                                                          
    },                                                                          
    category: {                                                                 
        type: 'string',                                                         
        required: false                                                         
    },                                                                          
    type: {                                                                     
        type: 'string',                                                         
        required: false                                                         
    }                                                                           
}
```

# Endpoints

# dorm-service-server.herokuapp.com/food

## Methods

### GET

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    url: "dorm-service-server.herokuapp.com/food"
})
.then(availFoods => _.chain(availFoods).values().each(console.log));
```

### POST

**Expected Parameters**

Food object to be stored in the database. The object must match the schema.

**Example Usage:**

```javascript
$.ajax({
    type: "POST",
    url: "dorm-service-server.herokuapp.com/food",
    contentType: "application/json",
    dataType: "json"
    data: JSON.stringify({
        "name": "Egg",
        "quantity": 10,
        "category": "Protein"
    }),
});
```

# dorm-service-server.herokuapp.com/food/:foodId

## Methods

### GET

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    url: "dorm-service-server.herokuapp.com/food/<some_food_id>"
})
.then(food => console.log(food));
```

### PUT

**Expected Parameters**

Food object parameters to be updated. Must exist in the schema.

**Example Usage:**

```javascript
$.ajax({
    type: "POST",
    url: "dorm-service-server.herokuapp.com/food/<some_food_id>", // Can be any food id
    contentType: "application/json",
    dataType: "json"
    data: JSON.stringify({
        "quantity": 45
    }),
});
```

### DELETE

**Expected Parameters**

None

**Example Usage:**

```javascript
$.ajax({
    type: "DELETE",
    url: "dorm-service-server.herokuapp.com/food/<some_food_id>", // Can be any food id
    contentType: "application/json",
    dataType: "json"
});
```