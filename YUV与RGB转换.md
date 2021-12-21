# YUV与RGB转换

## YUV分三种采样方式

![image](https://user-images.githubusercontent.com/17688273/135399216-4bbb16dc-ac66-4acb-a246-a8a15153a807.png)

```
    // magic num from wiki
    inline uint8_t rgb2y(uint8_t r, uint8_t g, uint8_t b)
    {
        return 0.299 * r + 0.587 * g + 0.114 * b;
    }

    inline uint8_t rgb2u(uint8_t r, uint8_t g, uint8_t b)
    {
        return -0.1687 * r - 0.3313 * g + 0.5 * b + 128;
    }

    inline uint8_t rgb2v(uint8_t r, uint8_t g, uint8_t b)
    {
        return 0.5 * r - 0.4187 * g - 0.0813 * b + 128;
    }

```

## YUV格式

* I420
* YV12
* NV12
* NV21

![image](https://user-images.githubusercontent.com/17688273/146864802-74372440-dc4c-4c98-a4b2-89de259a4f5b.png)


# 参考链接

- [YUV 格式与 RGB 格式的相互转换公式及C++ 代码](https://blog.csdn.net/liyuanbhu/article/details/68951683)
