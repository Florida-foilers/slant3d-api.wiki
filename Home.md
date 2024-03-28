Welcome to the slant3d-api wiki!

This github repository is for testing purposes.

# Using Sample Files for Testing

## Test 1

### Request
```
{ 
   "fileURL": "https://raw.githubusercontent.com/Florida-foilers/slant3d-api/78bb65c8db75976947289a176d2542ef1e0213a4/samples/Phone_Holder_x6.stl" 
}
```

### Response

Request URL: https://www.slant3dapi.com/api/slicer <br>
Request Method: POST <br>
Response Time: 36.676 seconds <br>
Response Status: 200 - OK

```
{
  "message": "Slicing successful",
  "data": {
    "price": 16.19
  }
}
```
## Test 2

### Request
```
{ 
   "fileURL": "https://raw.githubusercontent.com/Florida-foilers/slant3d-api/main/samples/Phone_Holder_x4.stl" 
}
```

### Response

Request URL: https://www.slant3dapi.com/api/slicer <br>
Request Method: POST <br>
Response Time: 1.902 seconds <br>
Response Status: 200 - OK

```
{
  "message": "Slicing successful",
  "data": {
    "price": 11.8
  }
}
```

## Test 3

### Request
```
{ 
   "fileURL": "https://raw.githubusercontent.com/Florida-foilers/slant3d-api/main/samples/Phone_Holder_x2.stl" 
}
```

### Response

Request URL: https://www.slant3dapi.com/api/slicer <br>
Request Method: POST <br>
Response Time: 2.512 seconds <br>
Response Status: 200 - OK

```
{
  "message": "Slicing successful",
  "data": {
    "price": 7.4
  }
}
```

## Test 4

### Request
```
{ 
   "fileURL": "https://raw.githubusercontent.com/Florida-foilers/slant3d-api/main/samples/Phone_Holder.stl" 
}
```

### Response

Request URL: https://www.slant3dapi.com/api/slicer <br>
Request Method: POST <br>
Response Time: 1.518 seconds <br>
Response Status: 200 - OK

```
{
  "message": "Slicing successful",
  "data": {
    "price": 5.2
  }
}
```


