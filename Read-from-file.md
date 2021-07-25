### Reading text data:
```cpp
file.read();
```
#### or with file path
```cpp
file.read("text.txt");
```
### Reading binary data:
```cpp
file.read({zer::file::Modifier::binary});
```
#### or with file path
```cpp
file.read("text.txt", {zer::file::Modifier::binary});
```
### Reading line by line:
```cpp
file.read({zer::file::Modifier::lines});
```
#### or with file path
```cpp
file.read("text.txt", {zer::file::Modifier::lines});
```
### Getting read data:
```cpp
std::string sData = file.data();
```
#### if you read line by line then you can
```cpp
std::vector<std::string> lines = file.lines();
```
or get a specific string
```cpp
std::string sLine = file.lineAt(index);
```