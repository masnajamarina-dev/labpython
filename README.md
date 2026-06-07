import requests
from bs4 import BeautifulSoup


url = f"https://www.omgtu.ru/general_information/the-structure/the-department-of-university.php"
response = requests.get(url)
raw = response.text

soup = BeautifulSoup(raw, 'html.parser')
all_links = soup.select('#pagecontent a')

parts = []
for a in all_links:
    parts.append(a.get_text(strip=True))

with open('uni.txt', 'w', encoding='utf-8') as f:
    for name in parts:
        f.write(name + '\n')
