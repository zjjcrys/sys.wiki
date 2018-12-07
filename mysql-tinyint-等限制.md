mysql 数据结构占用字节
tinyint      1 //最大是255
smallint     2
mediumint    3
int          4
bigint       8

数据结构后面存储统称为M，和存储值没关系，和显示宽度有关系。如果没有使用zerofill，M是没有用到的。反之M用来填充宽度
