## 了解如何手动读取 cfg 文件

你需要先学会开启游戏内控制台，这会是你 cfg 路上的得力助手 🤗 可以在网上搜索相关教程，有很多。

假设 cfg 文件夹内有一个 `jiting.cfg` 文件，你需要在控制台内输入 `exec jiting` 或 `exec jiting.cfg` 即可读取。

`.cfg` 后缀名可以省略。这是独属于 `.cfg` 文件的特性。CS2 在你未指定文件后缀名时会默认为 `.cfg` 文件。

如果读取正常，控制台应该会输出如下信息 😎：

```
[InputService] execing jiting
```

一个常见的报错信息是 💀：

```
[InputService] exec: couldn't exec '{*}cfg/jiting.cfg', unable to read file
```

这句话的意思是找不到对应的 cfg 文件 😭。也许你应该检查你存放 cfg 的文件夹是否正确，并检查输入的文件名是否正确 🤔

我们暂时还用不到这种独立的 cfg 文件。不过掌握这个是非常重要的。

## 如何让 cfg 文件在游戏启动时自动读取
- 使用 steam 启动项
  
在 steam 中右键 CS2，点击属性，可以看到一个输入启动选项的窗口。在这里输入 `+exec 文件名` 或 `+exec 目录/文件名` 即可。不同的启动项之间要加空格.  
注意启动项在 `exec` 前有一个 `+`。

> 例如在启动项中填写 `+exec jiting.cfg` 来自动加载上文提到的 cfg 文件.

- 使用 `autoexec.cfg` 文件
  
在 cfg 文件夹中找到 `autoexec.cfg` 文件（如果没有可以自行新建一个）。这个文件会在游戏启动时被自动读取，你可以在里面书写你的 cfg，不过这并不推荐。一个更好的做法是在里面使用 `exec` 来加载你自己另外的的 cfg 文件。

> 例如在 `autoexec.cfg` 中另起一行，填写 `exec jiting.cfg` 来自动加载上文提到的 CFG 文件.

5E 需要去 5E 平台的 5ebox 内额外配置启动项。完美平台会自动使用 steam 内的启动项。

[下一章节](https://github.com/eLecCap1taL/CS2-CFG-Wiki/wiki/3-%E7%AE%80%E5%8D%95%E7%9A%84%E6%8C%87%E4%BB%A4)