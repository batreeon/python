# python

## uv
```bash
pip3 install uv
uv init

echo 'export UV_DEFAULT_INDEX="https://pypi.tuna.tsinghua.edu.cn/simple"'>> ~/.zshrc
source ~/.zshrc

uv venv .venv -p 3.14
uv add requests
uv remove requests
```

## asyncio
使用async def定义一个coroutine，cotoutine需要变成task才能运行。
同一时间只有一个task能够运行，需要等待task主动交出控制权其他的task才能运行。

如何将coroutine变成task：

1. await coroutine
2. asyncio.create_task
3. asyncio.gather

task什么时候会交出空出控制权：

1. await
2. 函数运行完毕