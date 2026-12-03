---
title: 实现自己的ls命令
published: 2026-11-30    # 发布日期
description: 不仅仅是排列组合 # 显示在列表页的摘要
cover: /assets/images/ls.jpg    # 文章封面图（可选）
tags: [C,Linux]      # 标签
category: Linux系统   # 分类
draft: false             # 是否为草稿
---


# 实现自己的ls命令 ———— "gls"

## 先附上完整代码：

```c
#include <stdio.h>
#include <stdlib.h>
#include <dirent.h>
#include <string.h>
#include <sys/stat.h>
#include <pwd.h>
#include <grp.h>
#include <time.h>
#include <sys/ioctl.h>
#include <unistd.h>

// 定义结构体，保存文件名和文件详细信息

typedef struct{
    char name[256];
    struct stat st;
}fd;

// 类似“开关”的作用，默认“关闭”

int opall = 0;
int opinode = 0;
int oplong = 0;
int opsize = 0;
int optime = 0;
int oprev = 0;
int opR = 0;

// 使用宏函数处理位掩码st_mode,获得读，写，执行权限

void transAlpha(struct stat st,char buf[])
{
    // S_IFMT是文件类型掩码，通过按位与运算提取st_mode中的文件类型信息。
    switch(st.st_mode & S_IFMT){
        case S_IFREG: buf[0] = '-'; break;
        case S_IFDIR: buf[0] = 'd'; break;
        case S_IFLNK: buf[0] = 'l'; break;
        case S_IFCHR: buf[0] = 'c'; break;
        case S_IFBLK: buf[0] = 'b'; break;
        case S_IFIFO: buf[0] = 'p'; break;
        case S_IFSOCK: buf[0] = 's'; break;
    }

    // 读权限-->r   写权限-->w   执行权限-->x
    buf[1] = (st.st_mode & S_IRUSR) ? 'r' : '-';
    buf[2] = (st.st_mode & S_IWUSR) ? 'w' : '-';
    buf[3] = (st.st_mode & S_IXUSR) ? 'x' : '-';
    buf[4] = (st.st_mode & S_IRGRP) ? 'r' : '-';
    buf[5] = (st.st_mode & S_IWGRP) ? 'w' : '-';
    buf[6] = (st.st_mode & S_IXGRP) ? 'x' : '-';
    buf[7] = (st.st_mode & S_IROTH) ? 'r' : '-';
    buf[8] = (st.st_mode & S_IWOTH) ? 'w' : '-';
    buf[9] = (st.st_mode & S_IXOTH) ? 'x' : '-';
    buf[10] = '\0';
}

// 比较函数，按照文件名的字典序升序排列
int diccmp(const void *a,const void *b)
{
    fd* s1 = (fd*)a;
    fd* s2 = (fd*)b;
    return strcmp(s1->name,s2->name);
}

// 按照文件最后修改时间降序排列
void bubbleSort(fd a[],int len)
{
    // 简单冒泡排序
    for(int z=0;z<len-1;z++){
        for(int x=0;x<len-z-1;x++){
            if(a[x].st.st_mtime<a[x+1].st.st_mtime){
                fd temp = a[x];
                a[x] = a[x+1];
                a[x+1] = temp;
            }
        }
    }
}

// 打印函数，不同类型对应不同颜色

void Print(fd file)
{
    if(S_ISDIR(file.st.st_mode)){
        printf("\033[1;34m%s\033[0m",file.name);   // 蓝色
    }
    else if(S_ISLNK(file.st.st_mode)){
        printf("\033[1;36m%s\033[0m",file.name);   // 青色
    }
    else if(file.st.st_mode & S_IXUSR){
        printf("\033[1;32m%s\033[0m",file.name);   // 绿色
    }
    else{
        printf("%s",file.name);
    }
}

// 获取终端宽度

int getWidth()
{
    struct winsize ws;

    if(ioctl(STDOUT_FILENO,TIOCGWINSZ,&ws)==-1 || ws.ws_col==0){
        return 80;   // 无法获取终端宽度时，默认使用80列
    }

    return ws.ws_col;
}

// 获取文件名最大长度

int getMax(fd filedata[],int cnt)
{
    int max = 0;

    for(int i=0;i<cnt;i++){
        int len = strlen(filedata[i].name);
        if(len > max){
            max = len;
        }
    }

    return max;
}

// 确定列数

int getCol(int width,int max)
{
    int col = width/(max+2);   // +2是给空格留的空间

    // 保证最小列数为1
    if(col < 1){
        col = 1;
    }

    return col;
}

// 打印函数
void printCol(fd filedata[],int cnt,int col,int max)
{
    if(cnt==0){
        return;
    }

    // 实现向上取整，效果等价于ceil()函数
    int row = (cnt+col-1)/col;

    for(int i=0;i<row;i++){
        for(int j=0;j<col;j++){
            
            // 用j*row+i，可以通过行号和列号确定唯一“坐标”
            int index = j*row+i;

            // 防止数组越界
            if(index>=cnt){
                continue;
            }

            Print(filedata[index]);

            int len = strlen(filedata[index].name);
            int space = max-len+2;

            // 补充空格，实现对齐
            for(int k=0;k<space;k++){
                printf(" ");
            }
        }

        printf("\n");
    }
}

// 读取文件函数

void reDir(const char *path)
{
    // 用malloc在堆上动态申请空间，避免占用过多栈空间
    fd *filedata = malloc(sizeof(fd)*500);
    int cnt = 0;

    if(filedata == NULL){
        perror("malloc");
        return;
    }

    DIR *dir = opendir(path);
    if(dir == NULL){
        perror("opendir");
        free(filedata);   // 不成功要释放申请的内存
        return;
    }

    struct dirent *entry;

    while((entry = readdir(dir)) != NULL){
        // 跳过隐藏文件
        if(!opall && entry->d_name[0]=='.'){
            continue;
        }

        if(cnt>=500){
            break;
        }

        char newpath[1024];
        snprintf(newpath,sizeof(newpath),"%s/%s",path,entry->d_name);   // 拼接路径

        struct stat st;

        // 获取文件信息，使用lstat可以获取符号链接本身的信息
        if(lstat(newpath,&st)==-1){
            perror("lstat");
            continue;
        }

        strcpy(filedata[cnt].name,entry->d_name);
        filedata[cnt].st = st;
        cnt++;
    }

    closedir(dir);

    if(!optime){
        qsort(filedata,cnt,sizeof(filedata[0]),diccmp);
    }
    else{
        bubbleSort(filedata,cnt);
    }

    int width = getWidth();
    int max = getMax(filedata,cnt);
    int col = getCol(width,max);

    if(opR){
        printf("%s:\n",path);
    }

    if(oplong){
        if(!oprev){
            for(int i=0;i<cnt;i++){
                struct stat st = filedata[i].st;

                if(opinode){
                    printf("%llu ",(unsigned long long)st.st_ino);
                }
                if(opsize){
                    printf("%lld ",(long long)st.st_blocks);
                }

                char longprint[11];
                char timebuf[64];

                transAlpha(st,longprint);

                // 处理所有者，所属组名
                struct passwd *pw = getpwuid(st.st_uid);
                struct group *gr = getgrgid(st.st_gid);

                // 获取时间
                struct tm *tm_info = localtime(&st.st_mtime);

                if(tm_info == NULL){
                    perror("localtime");
                    continue;
                }

                // 按照特定格式打印时间
                strftime(timebuf,sizeof(timebuf),"%b %d %H:%M",tm_info);

                // 打印权限字符串，硬链接数，所有者用户名，所属组名，文件大小，修改时间
                printf("%s %llu %-8s %-8s %6lld %s ",longprint,
                (unsigned long long)st.st_nlink,
                pw ? pw->pw_name : "unknown",
                gr ? gr->gr_name : "unknown",
                (long long)st.st_size,timebuf);

                Print(filedata[i]);
                printf("\n");
            }
        }
        else{
            for(int i=cnt-1;i>=0;i--){
                struct stat st = filedata[i].st;

                if(opinode){
                    printf("%llu ",(unsigned long long)st.st_ino);
                }
                if(opsize){
                    printf("%lld ",(long long)st.st_blocks);
                }

                char longprint[11];
                char timebuf[64];

                transAlpha(st,longprint);

                struct passwd *pw = getpwuid(st.st_uid);
                struct group *gr = getgrgid(st.st_gid);
                struct tm *tm_info = localtime(&st.st_mtime);

                if(tm_info == NULL){
                    perror("localtime");
                    continue;
                }

                strftime(timebuf,sizeof(timebuf),"%b %d %H:%M",tm_info);
                printf("%s %llu %-8s %-8s %6lld %s ",longprint,
                (unsigned long long)st.st_nlink,
                pw ? pw->pw_name : "unknown",
                gr ? gr->gr_name : "unknown",
                (long long)st.st_size,timebuf);

                Print(filedata[i]);
                printf("\n");
            }
        }
    }
    // 反转数组，实现-r的逆序显示
    else if(oprev){
        fd *temp = malloc(sizeof(fd)*500);

        for(int i=0;i<cnt;i++){
            temp[i] = filedata[cnt-i-1];
        }

        printCol(temp,cnt,col,max);
        free(temp);
    }

    else{
        if(opinode){
            for(int i=0;i<cnt;i++){
                printf("%llu ",(unsigned long long)filedata[i].st.st_ino);
                Print(filedata[i]);
                printf("\n");
            }
        }
        else{
            printCol(filedata,cnt,col,max);
        }
    }

    if(opR){
    for(int k=0;k<cnt;k++){
        int i = oprev ? cnt-k-1 : k;

        // 跳过当前目录和上级目录，避免递归进入自身
        if(strcmp(filedata[i].name,".")==0 ||
           strcmp(filedata[i].name,"..")==0){
            continue;
        }
        if(S_ISDIR(filedata[i].st.st_mode)){
                char newpath[1024];
                snprintf(newpath,sizeof(newpath),"%s/%s",path,filedata[i].name);
                printf("\n");
                reDir(newpath);   // 递归遍历子目录
            }
        }
    }
    free(filedata);
}

int main(int argc,char *argv[])
{
    char *path[100];   // 存储指向字符串指针的数组
    int cnt = 0;

    // 读取命令
    for(int i=1;i<argc;i++){
        if(argv[i][0]=='-'){
            for(int j=1;argv[i][j]!='\0';j++){
                if(argv[i][j]=='a'){
                    opall = 1;
                }
                if(argv[i][j]=='i'){
                    opinode = 1;
                }
                if(argv[i][j]=='l'){
                    oplong = 1;
                }
                if(argv[i][j]=='s'){
                    opsize = 1;
                }
                if(argv[i][j]=='t'){
                    optime = 1;
                }
                if(argv[i][j]=='r'){
                    oprev = 1;
                }
                if(argv[i][j]=='R'){
                    opR = 1;
                }
            }
        }
        else{
            path[cnt++] = argv[i];
        }
    }

    if(cnt==0){
        reDir(".");
    }
    else{
        for(int i=0;i<cnt;i++){
            reDir(path[i]);   // 处理指定路径的情况
        }
    }

    return 0;
}
```

## 怎么考虑从零构建一个项目？

下面是我的一些思考过程：

### 怎么实现在终端中读到“-a”，“-alF”这类选项呢？

有关argc,argv,它们用于接收命令行参数，可以通过处理字符串的方式处理选项。

### 读到特定选项后，怎么实现单一选项或者组合的效果呢？

定义全局变量，初始化为0,起到类似开关的作用。

### 怎么打开文件夹，读文件？

**`opendir()`函数：**
函数原型：`DIR *opendir(const char *name);`
打开 name 指定的目录，返回一个指向目录流（DIR *）的指针。

**`readdir()`函数：**
函数原型：`struct dirent *readdir(DIR *dirp);`
从 dirp 指向的目录流中读取下一个目录条目，并将流的位置移动到下一个条目。成功时返回指向 struct dirent 的指针。

**`closedir()`函数：**
函数原型：`int closedir(DIR *dirp);`
关闭 dirp 指向的目录流。

### 如何获取文件名，序列号？

**dirent结构体**：

```c
struct dirent {
    ino_t          d_ino;       // inode 编号
    off_t          d_off;       // 目录流中的偏移量
    unsigned short d_reclen;    // 当前目录项记录的长度
    unsigned char  d_type;      // 文件类型
    char           d_name[];    // 文件名
};
```

通过d_ino获取文件编号，通过d_name获取文件名。

### 怎么获取文件的详细信息？

**stat结构体**

```c
struct stat {
    dev_t     st_dev;       // 文件所在设备的 ID
    ino_t     st_ino;       // inode 编号
    mode_t    st_mode;      // 文件类型和权限
    nlink_t   st_nlink;     // 硬链接数量
    uid_t     st_uid;       // 文件所有者的 UID
    gid_t     st_gid;       // 文件所属组的 GID
    dev_t     st_rdev;      // 特殊文件的设备 ID
    off_t     st_size;      // 文件大小（字节）
    blksize_t st_blksize;   // 文件系统 I/O 的最佳块大小
    blkcnt_t  st_blocks;    // 文件占用的块数
    time_t    st_atime;     // 最后访问时间
    time_t    st_mtime;     // 最后修改时间
    time_t    st_ctime;     // 文件状态最后改变时间
};
```

stat 结构体保存了文件的各种元数据信息，可以通过 stat() 或 lstat() 函数获取。
但stat和lstat也有差别，当路径指向符号链接时，stat() 获取的是链接目标的信息，而 lstat() 获取的是符号链接本身的信息。

### 怎么判断文件类型和权限？

获取 st_mode 后，可以通过位运算和宏函数判断文件类型与权限。

用到的宏函数：

| 宏函数 | 文件类型 | 说明 |
|--------|----------|------|
| `S_ISREG()` | 普通文件 | 判断是否为普通文件 |
| `S_ISDIR()` | 目录 | 判断是否为目录 |
| `S_ISLNK()` | 符号链接 | 判断是否为符号链接 |
| `S_ISCHR()` | 字符设备 | 判断是否为字符特殊文件 |
| `S_ISBLK()` | 块设备 | 判断是否为块特殊文件 |
| `S_ISFIFO()` | 管道文件 | 判断是否为命名管道 |
| `S_ISSOCK()` | 套接字 | 判断是否为套接字 |

权限信息可以通过位掩码获取，处理方法详见transAlpha函数。

### 如何实现文件排序？

分两种情况：按照文件名排序（字典序）和按照修改时间排序。

通常情况下，默认是按照字典序输出。在gls中，我使用qsort函数进行排序，排序用的的函数是diccmp，即按字典序排序。
如果有-t的指令，则需按照修改时间排序，我使用结构体中的st_mtime时间，搭配冒泡排序进行比较。

关于-r下的逆序显示，则无需专门写函数再处理一次，逆序输出即可。

### 如何实现在终端中对齐？

如果只是简单用printf输出的话，文件名排列杂乱，可读性很差。如果加上\n换行的话，又会导致输出过长，浪费大量空间。
所以要写一个能够根据终端大小，通过计算算出最大列数的函数。

在这之前，要通过 ioctl() 获取终端宽度，详见getWidth函数。
之后需要获取文件名最大长度，决定每一列需要的最大宽度，详见getMax函数。
获取到最大长度之后，通过计算算出列数，详见getCol函数。

在打印之前须知，ls列出文件是按列编号纵向往下排的，而不是一行填满填下一行，所以打印的处理比较特殊。
关于行数，行数需要向上取整，计算结果如果是带小数的的数字，则必须再加一行才能完全排下。这里不用ceil()函数处理，
而是通过公式 $row = (cnt+col-1)/col$ ，“col-1”是除数-1,根据c语言整数除法的特性，会舍弃小数位，只保留整数，如果加上一个
最大的余数col-1都不能整除出不一样的结果，则计算出了所需行数row。

`index = j*row+i`是将行列坐标与数组下标一一对应，实现按列排列的效果。

打印完文件名之后，需要通过输出空格调整格式，实现对齐，大体思路是用最长文件名长度减去该文件名的长度和列间距，详见printCol函数。

### 如何实现不同文件类型的颜色显示？

shell 中有一个名为 LS_COLORS 的变量, 改变了控制着如何显示 ls 的颜色。在终端中输入`echo $LS_COLORS`可以查看。
在gls中，使用 ANSI 转义序列实现简单的颜色输出。
比如：

```c
printf("\033[1;34m%s\033[0m",file.name);
```

- `\033[`：ANSI 转义序列的开始。

- `1`：表示高亮显示，表现为加粗，原生的ls显示是自带加粗的。

- `34`：表示蓝色。

- `m`：表示设置颜色和显示属性。

- `\033[0m`：恢复默认显示属性。

### 如何实现递归遍历？

-R 选项要求不仅显示当前目录，还要继续显示其中的子目录。

实现的话，需要打开当前目录，再读取目录中的条目，读取之后保存文件名和对应的文件信息。
之后遍历保存的文件数组，再判断当前条目是否为目录。如果是目录，则通过snprintf把路径拼接起来，再次调用reDir()。

同时需要特殊处理 `.` 和 `..` ：
`.` 表示当前目录，`..` 表示上级目录。递归需要跳过它们，如果不跳过它们，就可能不断进入自身或上级目录，形成无限递归。


## 实现过程中遇到的问题

### -R，-alR实现时容易报错(段错误)

一开始我是直接开了一个fd类型的数组，每次递归调用会占用很多栈空间，非常容易栈溢出。我怀疑可能是数组开大了或者是开小了，
但是尝试之后还是会报错。后来我将fd数组改为使用malloc()在堆上动态申请内存，不再报错了，也减少了递归过程中栈空间的占用。

### -l实现时对齐有问题

`ls -l`输出的几列对齐都有不同的规则：

| 列 | 内容 | 对齐方式 |
|---|---|---|
| 1 | 文件类型与权限 | **左对齐** |
| 2 | 硬链接数 | **右对齐** |
| 3 | 所有者 | **左对齐** |
| 4 | 所属组 | **左对齐** |
| 5 | 文件大小 | **右对齐** |
| 6 | 修改时间 | 固定格式不变 |
| 7 | 文件名 | **左对齐** |

由于文件大小有大有小，占用的宽度不同，加上没有在输出时控制对齐，导致格式很乱，在了解ls-l的对齐规则后，
我进行了修改：`printf("%s %llu %-8s %-8s %6lld %s "`，控制了对齐方式，也预留了固定的空间。

不过ls原生的计算方式和这个不同，我是固定下来了一个通常情况下足够大的值，能够满足大多数情况，
但是遇到很长的文件名的话，还是会存在部分没有对齐。

### 实现指定路径

在修改之前，gls无法实现指定路径，例如：`ls -a /home`。

如果要按照处理选项的方式处理路径的话，会有两个问题：

1. 路径没有办法保存，reDir函数是需要完整的路径的
2. 路径的拼接会存在问题

所以在main函数中，我定义了`char *path[100]`，用来保存读到的路径名，最后通过for循环读取。


## 一些需要积累的部分

### 实现了的ls选项：

| 选项 | 效果 |
|------|------|
| `-a` | 显示所有文件，包括以 `.` 开头的隐藏文件（以及 `.`、`..`） |
| `-l` | 长格式列出：权限、链接数、所有者、所属组、大小、修改时间、文件名 |
| `-R` | 递归列出子目录内容 |
| `-t` | 按修改时间排序，最新的在前 |
| `-r` | 反转排序顺序 |
| `-i` | 显示 inode 号 |
| `-s` | 显示每个文件占用的块数 |

### 用到的头文件：

| 头文件 | 函数 |
|---|---|
| `stdio.h` |  `printf()`、`perror()`、`snprintf()`  |
| `stdlib.h` |  `malloc()`、`free()`、`qsort()`  |
| `dirent.h` |  `opendir()`、`readdir()`、`closedir()`  |
| `string.h` |  `strcmp()`、`strlen()`、`strcpy()`  |
| `sys/stat.h` |  `struct stat`、`lstat()`  |
| `pwd.h` |  `getpwuid()`  |
| `grp.h` |  `getgrgid()`  |
| `time.h` |  `localtime()`、`strftime()`  |
| `sys/ioctl.h` |  `ioctl()`  |
| `unistd.h` |  `STDOUT_FILENO`  |

### 用到的结构体：

1. `struct dirent`

```c
struct dirent {
    ino_t          d_ino;       // inode 编号
    off_t          d_off;       // 目录流中的偏移量
    unsigned short d_reclen;    // 当前目录项记录的长度
    unsigned char  d_type;      // 文件类型
    char           d_name[];    // 文件名
};
```

2. `struct stat`

```c
struct stat {
    dev_t     st_dev;       // 文件所在设备的 ID
    ino_t     st_ino;       // inode 编号
    mode_t    st_mode;      // 文件类型和权限
    nlink_t   st_nlink;     // 硬链接数量
    uid_t     st_uid;       // 文件所有者的 UID
    gid_t     st_gid;       // 文件所属组的 GID
    dev_t     st_rdev;      // 特殊文件的设备 ID
    off_t     st_size;      // 文件大小（字节）
    blksize_t st_blksize;   // 文件系统 I/O 的最佳块大小
    blkcnt_t  st_blocks;    // 文件占用的块数
    time_t    st_atime;     // 最后访问时间
    time_t    st_mtime;     // 最后修改时间
    time_t    st_ctime;     // 文件状态最后改变时间
};
```

3. `struct passwd`

```c
struct passwd {
    char   *pw_name;      // 用户名
    char   *pw_passwd;    // 用户密码字段
    uid_t   pw_uid;       // 用户 ID
    gid_t   pw_gid;       // 用户所属的主组 ID
    char   *pw_gecos;     // 用户描述信息
    char   *pw_dir;       // 用户主目录
    char   *pw_shell;     // 用户登录 Shell
};
```

4. `struct group`

```c
struct group {
    char   *gr_name;      // 用户组名称
    char   *gr_passwd;    // 用户组密码字段
    gid_t   gr_gid;       // 用户组 ID
    char  **gr_mem;       // 用户组成员列表
};
```

5. `struct time`

```c
struct tm {
    int tm_sec;       // 秒（0~60）
    int tm_min;       // 分钟（0~59）
    int tm_hour;      // 小时（0~23）
    int tm_mday;      // 一个月中的第几天（1~31）
    int tm_mon;       // 月份（0~11，需要 +1）
    int tm_year;      // 从 1900 年开始计算的年份，需要 +1900
    int tm_wday;      // 星期几（0 表示星期日）
    int tm_yday;      // 一年中的第几天（0~365）
    int tm_isdst;     // 夏令时标志
};
```

6. `struct winsize`

```c
struct winsize {
    unsigned short ws_row;      // 终端高度（行数）
    unsigned short ws_col;      // 终端宽度（列数）
    unsigned short ws_xpixel;   // 终端宽度（像素）
    unsigned short ws_ypixel;   // 终端高度（像素）
};
```

### 打印时间用到的格式符

`strftime(timebuf,sizeof(timebuf),"%b %d %H:%M",tm_info);`

**`"%b %d %H:%M"`** 显示效果类似于`Nov 14 11:45`，接近原生ls的效果。

#### 一些其他格式符：

| 格式符  | 含义             | 示例       |
| ---- | -------------- | -------- |
| `%Y` | 四位年份           | 2026     |
| `%y` | 两位年份           | 26       |
| `%m` | 月份（01\~12）     | 12       |
| `%b` | 月份缩写           | Dec      |
| `%B` | 完整月份名称         | December |
| `%d` | 日期（01\~31）     | 03       |
| `%e` | 日期（空格补位）       | 3        |
| `%H` | 24 小时制（00\~23） | 20       |
| `%I` | 12 小时制（01\~12） | 08       |
| `%M` | 分钟（00\~59）     | 28       |
| `%S` | 秒（00\~60）      | 30       |
| `%p` | 上午或下午          | PM       |
| `%a` | 星期缩写           | Thu      |
| `%A` | 完整星期名称         | Thursday |