# Pro Stage - Mini Project: Async Web Scraper

Build a high-performance web scraper using asyncio and thread pools.

## Requirements
1. Accept a list of URLs.
2. Fetch pages concurrently using asyncio (aiohttp).
3. Parse and extract titles using a thread pool.
4. Save results to a JSON file.
5. Handle timeouts, retries, and network errors gracefully.
6. Profile memory and execution time.

## Starter Code
```python
import asyncio
import json
import time
from concurrent.futures import ThreadPoolExecutor

import aiohttp

async def fetch(session, url):
    # TODO: fetch URL with aiohttp
    pass
```
