## Get Help
`man ps`

## Normal Use
### 有两个不同的standard， BSD style and UNIX style, very unusual case you can use both style.
1. BSD style: for option, you do not need dash, e.g `ps aux`
2. UNIX style:  for option, you need a proceeding dash, e.g `ps -ef`

> Notice,  `ps aux` is **different** from `ps -aux`, 两种style下，同一个字母指代 option意思不同

### List All the processes 
1. UNIX:  `ps -ef`  

> `-f` full message,  `-e` = `-A`, **also** Display information about ~~other(not sure ?)~~ users' processes, including those without controlling terminals

2. BSD:   `ps ax`


### Sort by memory, cpu usage
`ps -r`

`top`

