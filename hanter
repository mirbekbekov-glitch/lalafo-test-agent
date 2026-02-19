import requests
from bs4 import BeautifulSoup

URL = "https://lalafo.kg/bishkek/nedvizhimost/kvartiry/arenda-kvartir"

headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
}

def parse():
    response = requests.get(URL, headers=headers, timeout=10)

    if response.status_code != 200:
        print("Ошибка загрузки:", response.status_code)
        return

    soup = BeautifulSoup(response.text, "html.parser")

    links = soup.find_all("a", href=True)

    results = []

    for link in links:
        href = link["href"]

        if "/ads/" in href:
            full_url = "https://lalafo.kg" + href if href.startswith("/") else href
            results.append(full_url)

    unique_results = list(set(results))

    print("Найдено объявлений:", len(unique_results))

    for url in unique_results[:10]:
        print(url)

if __name__ == "__main__":
    parse()
