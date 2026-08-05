# SECRET_MESSAGE-DECODER
DECODE MESSAGE OF HEX C0DE )
import requests
import re
import html


def decode_secret_message(url):
    response = requests.get(url)
    html_content = response.text

    table_match = re.search(r'<table[^>]*>(.*?)</table>', html_content, re.DOTALL)
    if not table_match:
        return

    table_html = table_match.group(1)
    cells = re.findall(r'<td[^>]*>(.*?)</td>', table_html, re.DOTALL)

    texts = []
    for cell in cells:
        text = re.sub(r'<[^>]+>', '', cell).strip()
        texts.append(html.unescape(text))

    data_cells = texts[3:]

    points = []
    for i in range(0, len(data_cells), 3):
        if i + 2 >= len(data_cells):
            break
        try:
            x = int(data_cells[i])
            char = data_cells[i + 1]
            y = int(data_cells[i + 2])
            points.append((x, char, y))
        except (ValueError, IndexError):
            continue

    if not points:
        return

    max_x = max(p[0] for p in points)
    max_y = max(p[2] for p in points)

    grid = [[' ' for _ in range(max_x + 1)] for _ in range(max_y + 1)]
    for x, char, y in points:
        grid[y][x] = char

    for row in reversed(grid):
        print(''.join(row))
