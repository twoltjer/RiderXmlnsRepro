# Rider xmlns issue repro

In Rider 2026.1.1 and earlier versions, xmlns imports using an alias that references multiple CLR namespaces fails to resolve. This makes multi-assembly WPF development more challenging, especially with collaborators using Visual Studio and Visual Studio Code (that prefer using aliases in this way).

## Screenshots

### Code editor
![img.png](img.png)

### Problems panel
![img_1.png](img_1.png)