# Schema

``` javascript
module.exports.model = {                                                        
    name: {                                                                     
        type: 'string',                                                         
        required: true                                                          
    },                                                                          
    ingredients: {                                                              
        type: 'array',                                                          
        required: true                                                          
    }                                                                           
}                                                                                                                                                               
module.exports.ingredient = {                                                   
    foodId: {                                                                   
        type: 'string',                                                         
        required: true                                                          
    },         
    foodName: {
        type: 'string',
        required: true
    },                                                                 
    quantity: {                                                                 
        type: 'number',                                                         
        required: true                                                          
    }                                                                           
}
```

# Endpoints

**dorm-service-server.herokuapp.com/recipe**

## Methods

### GET

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    url: "dorm-service-server.herokuapp.com/recipe"
})
.then(recipes => _.chain(recipes).values().each(console.log));
```

### POST

**Expected Parameters**

Recipe object to be stored in the database. The object must match the schema.

**Example Usage:**

```javascript
$.ajax({
    type: "POST",
    url: "dorm-service-server.herokuapp.com/recipe",
    contentType: "application/json",
    dataType: "json"
    data: JSON.stringify(recipeObject),
});
```

**dorm-service-server.herokuapp.com/recipe/:recipeId**

## Methods

### GET

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    url: "dorm-service-server.herokuapp.com/recipe/<some_recipe_id>"
})
.then(recipe => console.log(recipe));
```

### PUT

**Expected Parameters**

Food object parameters to be updated. Must exist in the schema.

**Example Usage:**

```javascript
$.ajax({
    type: "PUT",
    url: "dorm-service-server.herokuapp.com/recipe/<some_recipe_id>", // Can be any recipe id
    contentType: "application/json",
    dataType: "json"
    data: JSON.stringify({
        name: "Some Other Recipe Name"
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
    url: "dorm-service-server.herokuapp.com/recipe/<some_recipe_id>",
    contentType: "application/json",
    dataType: "json"
});
```

**dorm-service-server.herokuapp.com/recipe/:recipeId/canMake**

## Methods

### GET

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    url: "dorm-service-server.herokuapp.com/recipe/<some_recipe_id>/canMake"
})
.then(canMake => console.log("I " + canMake ? "can" : "can't" + " make it!"));
```

**dorm-service-server.herokuapp.com/recipe/:recipeId/make**

## Methods

### PUT

**Expected Parameters:**

None

**Example Usage:**
```javascript
$.ajax({
    type: "PUT",
    url: "dorm-service-server.herokuapp.com/recipe/<some_recipe_id>/make",
    contentType: "application/json",
    dataType: "json"
});
```