所处位置：[/pages/index/index.js](https://github.com/choyri/WeGifun/blob/master/pages/index/index.js#L6)

每个课程块的高度为 200 rpx。

第一大节 `(1, 2)` 与第二大节 `(3, 4)`、第三大节 `(5, 6)` 与第四大节 `(7, 8)` 纵向间隔 10 rpx。

第二大节 `(3, 4)` 与第三大节 `(5, 6)`、第四大节 `(7, 8)` 与第五大节 `(9, 10)` 纵向间隔 15 rpx。

| 第几节 | style.top / 单位 rpx            | 即                  |
|:------:|:--------------------------------|:--------------------|
| 1      | (1-1) * 200                     | (1-1) * 210         |
| 2      | (2-1) * 200 + 10                | (2-1) * 210         |
| 3      | (3-1) * 200 + 10 + 15           | (3-1) * 210 + 5     |
| 4      | (4-1) * 200 + 10 + 15 + 10      | (4-1) * 210 + 5     |
| 5      | (5-1) * 200 + 10 + 15 + 10 + 15 | (5-1) * 210 + 5 + 5 |

## 示例

<a href="http://ws1.sinaimg.cn/large/6055e6d6gy1fgh61udtiej20u01fejug.jpg"><img src="http://ws1.sinaimg.cn/large/6055e6d6gy1fgh61udtiej20u01fejug.jpg" width="600" alt="示例"></a>