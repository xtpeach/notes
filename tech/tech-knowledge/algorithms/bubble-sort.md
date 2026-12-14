---
title: 冒泡排序
notebook: 专业知识
section: 算法设计
source: OneNote 本地全文索引导出
---

# 冒泡排序

冒泡排序

优化前：

//按照刚才那个动图进行对应

//冒泡排序两两比较的元素是没有被排序过的元素--->

public void bubbleSort(int[] array){

for(int i=0;i<array.length-1;i++){//控制比较轮次，一共 n-1 趟

for(int j=0;j<array.length-1-i;j++){//控制两个挨着的元素进行比较

if(array[j] > array[j+1]){

int temp = array[j];

array[j] = array[j+1];

array[j+1] = temp;

}

}

}

}

优化后：

public static int[] bubbleSort(int[] arr) {

if (arr == null || arr.length < 2) {

return arr;

}

for (int i = 0; i < arr.length - 1; i++) {

boolean isSorted  = true;//有序标记，每一轮的初始是true

for (int j = 0; j < arr.length -i - 1; j++) {

if (arr[j + 1] < arr[j]) {

isSorted  = false;//有元素交换，所以不是有序，标记变为false

int t = arr[j];

arr[j] = arr[j+1];

arr[j+1] = t;

}

}

//一趟下来是否发生位置交换，如果没有交换直接跳出大循环

if(isSorted )

break;

}

return arr;

}

## 相关笔记

- [排序算法](sorting-algorithms.md)
