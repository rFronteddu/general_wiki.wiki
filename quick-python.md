* [Asyncio](https://github.com/rFronteddu/general_wiki/wiki/quick-python#asyncio)


## Asyncio
Run multiple workers
```python
import asyncio

async def worker(name):
    while True:
        print(f"{name} working")
        await asyncio.sleep(1)

async def main():
    await asyncio.gather(
        worker("A"),
        worker("B"),
        worker("C"),
    )

asyncio.run(main())
```