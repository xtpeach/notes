---
title: JavaScript<新兴的 API>
notebook: 专业技能
section: JavaScript
source: OneNote 本地全文索引导出
---

# JavaScript<新兴的 API>

JavaScript<新兴的 API>

随着 HTML5的出现，面向位来 Web 应用的 JavaScript API 也得到了极大的发展。这些 API 没有包含在 HTML5规范中，而是各自有各自的规范。但是，它们都属于“HTML5相关的 API”。无论如何，浏览器已经着手实现这些 API，而 Web 应用开发人员也都开始使用它们了。很多 API 都带有特定于浏览器的前缀，比如微软是 ms，而 Chrome 和 Safari 是 webkit。通过添加这些前缀，不同的浏览器可以测试还在开发中的新 API，不过请记住，去掉前缀之后的部分在所有浏览器中都是一致的。

requestAnimationFrame()

-------------------------------------------------------------------------------

很长时间以来，计时器和循环间隔一直都是 JavaScript 动画的最核心技术。虽然 CSS 变换及动画为 Web 开发人员提供了实现动画的简单手段，但 JavaScript 动画开发领域的状况这些年来并没有大的变化。Firefox 4最早为 JavaScript 动画添加了一个新 API，即 mozRequestAnimationFrame()。这个方法会告诉浏览器：有一个动画开始了。进而浏览器就可以确定重绘的最佳方式。

早期动画循环

-------------------------------------------------------------------------------

在 JavaScript 中创建动画的典型方式，就是使用 setInterval()方法来控制所有动画。以下是一个使用 setInterval()的基本动画循环：

doAnimation1();

doAnimation2();

// 其他动画

function updateAnimations(){

}

setInterval(updateAnimations, 100);

(function(){

})();

为了创建一个小型动画库，updateAnimations()方法就得不断循环地运行每个动画，并相应地改变不同元素的状态（例如，同时显示一个新闻跑马灯和一个进度条）。如果没有动画需要更新，这个方法可以退出，什么也不用做，甚至可以把动画循环停下来，等待下一次需要更新的动画。
