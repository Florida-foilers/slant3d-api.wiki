Welcome to the slant3d-api wiki!

This github repository is for testing purposes.

# Using Sample Files for Testing the Slicer Feature
Slicing times ranged from 1.5 seconds for a small STL to 36.7 seconds for an STL that has the same shape as the first STL but with six of the same item.  The print cost is more economical per unit the more items on the print bed starting at $5.20 for a single item and $2.70 per item when printing 6 of them at once.

## Test 1 - Slicer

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
## Test 2 - Slicer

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

## Test 3 - Slicer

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

## Test 4 - Slicer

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


