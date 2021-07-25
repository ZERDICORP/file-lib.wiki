### Writing text data:
```cpp
file.write("Hello, world!");
```
#### or with file path
```cpp
file.write("Hello, world!", "text.txt");
```
### Writing binary data:
```cpp
file.write(binaryData, {zer::file::Modifier::binary});
```
#### or with file path
```cpp
file.write(binaryData, "image.png", {zer::file::Modifier::binary});
```