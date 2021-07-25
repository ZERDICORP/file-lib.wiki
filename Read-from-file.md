### Reading text data:
```cpp
file.read();
```
### Reading binary data:
```cpp
file.read({zer::file::Modifier::binary});
```
### Getting read data:
```
std::string sData = file.data();
```