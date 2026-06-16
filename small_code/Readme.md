项目图片原图：we.jpg
实现代码：small_code.ipynb
实现语言：python
前端代码： viewer.html
本项目用于测试同一张图片在不同手机屏幕尺寸下的显示一致性。

## 项目思路

不同手机屏幕比例不同，如果直接强行全屏铺满图片，会导致图像拉伸失真。  
因此本项目采用保持原图宽高比的显示策略：

- Python 对原图进行统一预处理；
- 保持原图宽高比，不进行非等比拉伸；
- 前端根据横竖屏状态进行显示；
- 竖屏时固定图片宽度；
- 横屏时固定图片高度；
- 尽量减少不同手机端的视觉差异。

## 技术栈

- Python
- OpenCV
- HTML
- CSS
- JavaScript

## 运行方式

安装依赖：

```bash
pip install -r requirements.txt