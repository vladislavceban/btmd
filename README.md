 # This script automates the process of posting household appliance listings on a website using Selenium and PyAutoGUI.
import os
import shutil
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
import pyautogui as pag
from bs4 import BeautifulSoup
import pyperclip  # Для буфера обмена
from IP import API, KEY  # Импорт ключей API и KEY
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support.ui import Select
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.keys import Keys
from selenium.common.exceptions import TimeoutException, WebDriverException, NoSuchElementException
import itertools
import time  # Убедитесь, что модуль time импортирован
from PIL import Image  # Импортируем Image из PIL
#python3 -m py_compile 999.py 
#cd /Users/egorceban/Downloads && python -m py_compile 999.py

# Инициализация WebDriver
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))

# Create a requests Session with retries and timeouts to avoid immediate failures
def get_requests_session(retries: int = 3, backoff_factor: float = 0.5, status_forcelist: tuple = (429, 500, 502, 503, 504)):
    """Return a requests.Session configured with a Retry strategy.

    This helps when transient network errors occur (temporary DNS issues, brief server flaps, etc.).
    """
    session = requests.Session()
    retry = Retry(
        total=retries,
        read=retries,
        connect=retries,
        backoff_factor=backoff_factor,
        status_forcelist=status_forcelist,
        allowed_methods=["GET", "POST"]
    )
    adapter = HTTPAdapter(max_retries=retry)
    session.mount("https://", adapter)
    session.mount("http://", adapter)
    return session

# global session used for all requests
session = get_requests_session()

# Функция для загрузки файла по ссылке
def download_file(url, filename):
    try:
        response = session.get(url, stream=True, timeout=15)
        response.raise_for_status()
        with open(filename, 'wb') as f:
            for chunk in response.iter_content(chunk_size=8192):
                f.write(chunk)
            print(f'Файл {filename} успешно сохранён.')
    except requests.exceptions.ConnectionError as e:
        print(f"Could not reach host while downloading {url}. Are you offline or behind a proxy? ({e})")
    except requests.exceptions.RequestException as e:
        print(f'Произошла ошибка при загрузке файла: {e}')

# Функция для получения URL изображений (<div class="styles_content__main__images___VYpA"><div class="styles_container__Ff7ws"><div class="styles_carousel___pnWc" data-testid="media-block"><div class="styles_thumbs___HH_N"><div class="styles_thumbs__item__yEYOh styles_image__6JOBV"><button id="0"><img alt="image thumb" class="styles_thumbs__item__image__uGEfM styles_active__heGcK" id="thumb-0" data-type="thumb" src="https://i.simpalsmedia.com/999.md/BoardImages/320x240/4745f1cffb116214fad5dee38ca8fc36.jpg"></button></div><div class="styles_thumbs__item__yEYOh styles_image__6JOBV"><button id="1"><img alt="image thumb" class="styles_thumbs__item__image__uGEfM" id="thumb-1" data-type="thumb" src="https://i.simpalsmedia.com/999.md/BoardImages/320x240/3817618ec635ddf4205bc421561d0846.jpg"></button></div><div class="styles_thumbs__item__yEYOh styles_image__6JOBV"><button id="2"><img alt="image thumb" class="styles_thumbs__item__image__uGEfM" id="thumb-2" data-type="thumb" src="https://i.simpalsmedia.com/999.md/BoardImages/320x240/8674e00f4875081e90f5391d9d1648e2.jpg"></button></div><div class="styles_thumbs__item__yEYOh styles_image__6JOBV"><button id="3"><img alt="image thumb" class="styles_thumbs__item__image__uGEfM" id="thumb-3" data-type="thumb" src="https://i.simpalsmedia.com/999.md/BoardImages/320x240/b6af376ad246fee3b33325b934330776.jpg"></button></div><div class="styles_thumbs__item__yEYOh styles_image__6JOBV"><button id="4"><img alt="image thumb" class="styles_thumbs__item__image__uGEfM" id="thumb-4" data-type="thumb" src="https://i.simpalsmedia.com/999.md/BoardImages/320x240/44f25c4a5b4d637215377075f61d1402.jpg"></button><span class="styles_thumbs__item__more__ER3ai">Ещё 6 фото</span></div></div><div class="styles_slider__wrapper__overlay__dSB7I"><div><div class="slick-slider styles_slider__7koKh slick-initialized" dir="ltr"><button class="styles_arrow__MZ5w3 styles_arrow__prev__nwM19 styles_arrow__disabled__2GhUK styles_images-slider__AihtW no-print" data-testid="carousel-arrow-prev"></button><div class="slick-list"><div class="slick-track" style="width: 3980px; opacity: 1; transform: translate3d(0px, 0px, 0px);"><div data-index="0" class="slick-slide slick-active slick-current" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="0" data-fancybox-index="0" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//4745f1cffb116214fad5dee38ca8fc36.jpg" class="styles_slider__content__5atpz" data-fancybox-init="0"><img alt="4745f1cffb116214fad5dee38ca8fc36.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//4745f1cffb116214fad5dee38ca8fc36.jpg"></button></div></div></div><div data-index="1" class="slick-slide slick-active" tabindex="-1" style="outline: none; width: 398px;" aria-hidden="false"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="1" data-fancybox-index="1" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//3817618ec635ddf4205bc421561d0846.jpg" class="styles_slider__content__5atpz" data-fancybox-init="1"><img alt="3817618ec635ddf4205bc421561d0846.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//3817618ec635ddf4205bc421561d0846.jpg"></button></div></div></div><div data-index="2" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="2" data-fancybox-index="2" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//8674e00f4875081e90f5391d9d1648e2.jpg" class="styles_slider__content__5atpz" data-fancybox-init="2"><img alt="8674e00f4875081e90f5391d9d1648e2.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//8674e00f4875081e90f5391d9d1648e2.jpg"></button></div></div></div><div data-index="3" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="3" data-fancybox-index="3" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//b6af376ad246fee3b33325b934330776.jpg" class="styles_slider__content__5atpz" data-fancybox-init="3"><img alt="b6af376ad246fee3b33325b934330776.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//b6af376ad246fee3b33325b934330776.jpg"></button></div></div></div><div data-index="4" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="4" data-fancybox-index="4" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//44f25c4a5b4d637215377075f61d1402.jpg" class="styles_slider__content__5atpz" data-fancybox-init="4"><img alt="44f25c4a5b4d637215377075f61d1402.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//44f25c4a5b4d637215377075f61d1402.jpg"></button></div></div></div><div data-index="5" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="5" data-fancybox-index="5" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//056b30da497e7760478dd5136d4130f1.jpg" class="styles_slider__content__5atpz" data-fancybox-init="5"><img alt="056b30da497e7760478dd5136d4130f1.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//056b30da497e7760478dd5136d4130f1.jpg"></button></div></div></div><div data-index="6" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="6" data-fancybox-index="6" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//9926747399f998d4984c384608db2b61.jpg" class="styles_slider__content__5atpz" data-fancybox-init="6"><img alt="9926747399f998d4984c384608db2b61.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//9926747399f998d4984c384608db2b61.jpg"></button></div></div></div><div data-index="7" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="7" data-fancybox-index="7" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//a6a9084927ca481bbc5abfb4f86050c9.jpg" class="styles_slider__content__5atpz" data-fancybox-init="7"><img alt="a6a9084927ca481bbc5abfb4f86050c9.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//a6a9084927ca481bbc5abfb4f86050c9.jpg"></button></div></div></div><div data-index="8" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="8" data-fancybox-index="8" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//4589cddd1c7e89ad720cf0173741c15c.jpg" class="styles_slider__content__5atpz" data-fancybox-init="8"><img alt="4589cddd1c7e89ad720cf0173741c15c.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//4589cddd1c7e89ad720cf0173741c15c.jpg"></button></div></div></div><div data-index="9" class="slick-slide" tabindex="-1" style="outline: none; width: 398px;"><div><div class="styles_carousel__item__zayb8" tabindex="-1" style="width: 100%; display: inline-block;"><button data-fancybox="gallery-d-10-0-4745f1cffb116214fad5dee38ca8fc36.jpg" data-index="9" data-fancybox-index="9" data-src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//103a7bb8831b9f1c59518112f17fa7ea.jpg" class="styles_slider__content__5atpz" data-fancybox-init="9"><img alt="103a7bb8831b9f1c59518112f17fa7ea.jpg" class="styles_slider__image__oG_im" src="https://i.simpalsmedia.com/999.md/BoardImages/900x900//103a7bb8831b9f1c59518112f17fa7ea.jpg"></button></div></div></div></div></div><button class="styles_arrow__MZ5w3 styles_arrow__next__MB4se styles_images-slider__AihtW no-print" data-testid="carousel-arrow-next"></button><ul class="slick-dots styles_slick__dots__K6wfI"><li class="slick-active styles_slick__dotitem__0UP2_ styles_slick__dotactive__QymrW"><button>1</button></li><li class="styles_slick__dotitem__0UP2_ styles_slick__dotfixed__1w3y_"><button>2</button></li><li class="styles_slick__dotitem__0UP2_ styles_slick__dotfixed__1w3y_"><button>3</button></li><li class="styles_slick__dotitem__0UP2_ styles_slick__dotnear__9aLzk"><button>4</button></li><li class="styles_slick__dotitem__0UP2_ styles_slick__dotfar__LJhsw styles_slick__dotedge__jhL8H"><button>5</button></li></ul></div></div><div class="styles_next__slide__overlay__satmL"></div></div></div></div></div>)
def get_image_urls(url):
    try:
        response = session.get(url, timeout=10)
        response.raise_for_status()
        soup = BeautifulSoup(response.text, 'html.parser')
        images = soup.select('button[data-fancybox^="gallery"] img')[:11]
        return [img['src'] for img in images if 'src' in img.attrs]  # Проверка наличия атрибута
    except requests.exceptions.ConnectionError as e:
        print(f"Could not reach host when fetching images from {url}. Are you offline? ({e})")
        return []
    except requests.exceptions.RequestException as e:
        print(f'Ошибка при получении страницы: {e}')
        return []
    except Exception as e:
        print(f'Ошибка: {e}')
        return []

# Функция для получения информации о продукте
def get_product_info(url):
    # Установите заголовки
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36'
    }

    # Выполните GET-запрос
    try:
        response = session.get(url, headers=headers, timeout=10)
    except requests.exceptions.RequestException as e:
        print(f"Could not reach host when fetching product info from {url}. Are you offline? ({e})")
        return None, None, None

    # Проверьте ответ
    if response.ok:
        print("Запрос успешен")
        soup = BeautifulSoup(response.text, 'html.parser')

        # Извлеките название продукта
        title = soup.find('h2')
        title_text = title.text.strip() if title else "Название отсутствует."  # Обработка NoneType

        # Извлеките цену (<span class="styles-module-scss-module__xfS9HW__price__main">14 500 MDL</span>)
        price = soup.select_one('span.styles-module-scss-module__xfS9HW__price__main')
        price_text = price.get_text(strip=True) if price else 'Цена отсутствует.'  # Обработка NoneType

        # Попробуем найти блок описания, учитывая возможные изменения в именах классов
        description_div = soup.find(
            'div',
            class_=lambda c: bool(c) and (
                ('description__body' in c) if isinstance(c, str) else 'description__body' in c
            )
        )
        # Альтернативно ищем по более общему селектору внутри блока с itemprop="description"
        if not description_div:
            description_div = soup.find(attrs={"itemprop": "description"})
        description_text = description_div.get_text(separator='\n', strip=True) if description_div else ''
        print("Информация скопирована в буфер обмена:\n", title_text, price_text, description_text)
        return title_text, price_text, description_text
    else:
        print(f"Произошла ошибка: {response.status_code}")
        return None, None, None

# Инициализация WebDriver
driver = webdriver.Chrome()  # Убедитесь, что у вас правильно установлен ChromeDriver
try:
    profile_url = "https://999.md/ru/profile/EgorCeban"
    driver.get(profile_url)
    pag.confirm("Are you sure you want to post this listing?")
    time.sleep(1)  # Небольшая пауза перед принятием alert

    updated_url = driver.current_url  # Получаем текущий URL из браузера

    print(f"Используемый URL: {updated_url}")

    # Получаем данные о продукте (<div class="styles_title__container__nDqbR"><h2 class="styles_title__EC0AQ"></h2><div class="styles_title__carousel__elements___Gt9k"><div class="styles_onboarding__wrapper__80zrx" data-onboarding="advert-carousel-actions"><div class="styles_favorite__MfHsA"><input id="favoriteCheckbox" class="styles_favorite__checkbox__GaAjB" type="checkbox"><label for="favoriteCheckbox" class="styles_favorite__label__vAXI7" data-testid="add-to-favorite-title"></label></div><div class="styles_share__1lfE3"><button><i class="icon-rd-share"></i></button></div></div></div></div>)
    title_text, price_text, description_text = get_product_info(updated_url)

    if title_text is None or price_text is None or description_text is None:
        print("Не удалось получить информацию о продукте.")

    # Получение изображений
    image_urls = get_image_urls(updated_url)

    if image_urls:
        print(f'Найдено {len(image_urls)} изображений.')
        directory = os.path.expanduser('~/Downloads/downloaded_images')  # Используем кросс-платформенный путь

        os.makedirs(directory, exist_ok=True)
        for i, img_url in enumerate(image_urls):
            # Преобразуем относительный путь к абсолютному URL, если нужно
            if not img_url.startswith('http'):
                base_url = updated_url.rsplit('/', 1)[0] + "/"
                img_url = base_url + img_url

            filename = os.path.join(directory, f'image_{i + 1}.jpg')
            download_file(img_url, filename)
    else:
        print('Изображения не найдены.')
    clipboard_text = pyperclip.paste()  # 
    
# Получаем текст из буфера обмена для вставки
except TimeoutException:
    print("Тайм-аут при ожидании alert")
    time.sleep(1)  # Небольшая пауза перед принятием alert
    pass  # Continue execution even if alert fails

except Exception as e:
    print(f"Ошибка при работе с alert: {e}")
    pass  # Continue execution even if alert fails
# Функция для обработки объявления для стиральных машин
def process_washing(title_text, description_text, price_text):
    try:
        pag.confirm("Are you sure you want to post this listing?")
        active_element = driver.switch_to.active_element
        print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        # Then continue with existing posting logic (Активный элемент: a с текстом 'Стиральные и сушильные машины', id: '', class: '', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': '', 'href': 'https://999.md/ru/list/household-appliances/washing-machines', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 18, 'width': 237}, 'location': {'x': 219, 'y': 186}) (<a data-testid="breadcrumb-/list/household-appliances/washing-machines" href="/ru/list/household-appliances/washing-machines"><span>Стиральные и сушильные машины</span></a>)
        washing_link = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((
                By.XPATH,
                "//a[contains(@href, '/ru/list/household-appliances/washing-machines')]//span[text()='Стиральные и сушильные машины']"
            ))
        )
        if washing_link:
            print("Объявление для стиральных машин выбрано.")
            # First parse the product info
            title_text, price_text, description_text = get_product_info(driver.current_url)
            if not (title_text and price_text and description_text):
                print("Не удалось получить информацию о продукте для Wash")
                return False
            # Get images
            image_urls = get_image_urls(driver.current_url)
            if image_urls:
                print(f'Найдено {len(image_urls)} изображений для Wash.')
                directory = os.path.expanduser('~/Downloads/downloaded_images')  # Используем кросс-платформенный путь
                os.makedirs(directory, exist_ok=True)
                for i, img_url in enumerate(image_urls):
                    if not img_url.startswith('http'):
                        base_url = driver.current_url.rsplit('/', 1)[0] + "/"
                        img_url = base_url + img_url
                    filename = os.path.join(directory, f'image_{i + 1}.jpg')
                    download_file(img_url, filename)
            else:
                print('Изображения не найдены для Wash.')
                return False
            url = "https://999.md/ru/add?category=household-appliances&subcategory=household-appliances%2Fwashing-machines"
            driver.get(url)
            pag.sleep(2)
            try:
                select_elem = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='7-input']"))
                )
                driver.execute_script("arguments[0].click();", select_elem)
                select_elem.click()
                print("Клик по элементу с data-testid='7-input' выполнен для Wash")
                Kishinev = "Кишинёв мун."
                driver.switch_to.active_element.send_keys(Kishinev)
                driver.switch_to.active_element.send_keys(Keys.ENTER)
                print("Выбран пункт 'Кишинёв мун.' для Wash")
                active = driver.switch_to.active_element
                active.send_keys(Keys.TAB)
                active = driver.switch_to.active_element
                pyperclip.copy(price_text)
                active.send_keys(pyperclip.paste())
                pag.press('tab')
                pag.press('tab')
                pag.press('down')
                pag.press('enter')
                print("Выпадающий список для Wash найден и открыт.")
            except Exception as e:
                print("Ошибка при открытии выпадающего списка для Wash:", e)
            try:                # Поиск и выбор опции "Б/у"
                used_option = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.XPATH, "//div[@role='option']//span[contains(text(), 'Б/у')]"))
                )
                print(f"Опция 'Б/у' найдена" )
                driver.execute_script("arguments[0].click();", used_option)
            except Exception as e:
                print("Ошибка Dishwashers:", e)
            try:
                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ru"))
                )
                print("Поле ввода заголовка найдено для Dishwashers")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ro"))
                )
                print("Поле ввода заголовка найдено для Dishwashers")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

            except Exception as e:
                print("Ошибка при вводе заголовка для Dishwashers:", e)

            try:  #  label с текстом 'Добавить фото', id: '', class: 'styles_upload__label___aItL', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': 'None', 'href': 'None', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 80, 'width': 568}, 'location': {'x': 228, 'y': 2406}
                upload_label_ac = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "label[for='upload-photo']"))
                )
                ActionChains(driver).move_to_element(upload_label_ac).perform()
                print("Клик по upload-label через ActionChains для Dishwashers")
                pag.sleep(3)
                ActionChains(driver).send_keys(Keys.DOWN + Keys.ENTER).perform()
                # Навигация для выбора файла
                driver.execute_script("arguments[0].scrollIntoView(true);", upload_label_ac)
                driver.execute_script("arguments[0].click();", upload_label_ac)
                active_element = driver.switch_to.active_element
                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")
                pag.sleep(10)

                pag.press('down')
                pag.press('enter')
                pag.press('down')
                pag.press('enter')
                pag.keyDown('shift')
                pag.press('right', presses=5)
                pag.press('down', presses=2)
                pag.keyUp('shift')
                pag.press('enter')
                pag.keyDown('shift')
                pag.confirm("Are you sure you want to post this listing?")
                pag.sleep(3)

                pag.press('command', presses=1, interval=1)
                driver.switch_to.active_element.send_keys('g')
                pag.press('F')
                pag.keyDown('command')
                pag.press('G')
                pag.keyUp('command')

                pag.typewrite('lfktt')
                pag.keyUp('shift')
                pag.press('enter')
                pag.sleep(3)
                pag.press('esc')
                pag.press('enter')
                pag.sleep(3)

            except Exception as e:
                print("Ошибка при выборе из выпадающего списка для Wash:", e)

                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        else:
            print("Кнопка для Wash не найдена.")
    except Exception as e:
        print("Ошибка в операции для Wash:", e)
        return False

# Функция для обработки объявления для посудомоечных машин
def process_dishwashers(title_text, description_text, price_text):
    try:
        pag.confirm("Are you sure you want to post this listing?")
        active_element = driver.switch_to.active_element
        print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        dishwashers_link = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((
                By.XPATH,
                "//a[contains(@href, '/ru/list/household-appliances/dishwashers')]//span[text()='Посудомоечные машины']"
            ))
        )
        if dishwashers_link:
            print("Объявление для посудомоечных машин выбрано.")
            # First parse the product info
            title_text, price_text, description_text = get_product_info(driver.current_url)
            if not (title_text and price_text and description_text):
                print("Не удалось получить информацию о продукте для Dishwashers")
                return False

            # Get images
            image_urls = get_image_urls(driver.current_url)
            if image_urls:
                print(f'Найдено {len(image_urls)} изображений для Dishwashers')
                directory = os.path.expanduser('~/Downloads/downloaded_images')  # Используем кросс-платформенный путь
                os.makedirs(directory, exist_ok=True)
                for i, img_url in enumerate(image_urls):
                    if not img_url.startswith('http'):
                        base_url = driver.current_url.rsplit('/', 1)[0] + "/"
                        img_url = base_url + img_url
                    filename = os.path.join(directory, f'image_{i + 1}.jpg')
                    download_file(img_url, filename)
            else:
                print('Изображения не найдены для Dishwashers.')
                return False

            url = "https://999.md/ru/add?category=household-appliances&subcategory=household-appliances%2Fdishwashers"
            driver.get(url)
            pag.sleep(2)

            try:
                select_elem = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='7-input']"))
                )
                driver.execute_script("arguments[0].click();", select_elem)
                select_elem.click()
                print("Клик по элементу с data-testid='7-input' выполнен для Dishwashers")
                Kishinev = "Кишинёв мун."
                driver.switch_to.active_element.send_keys(Kishinev)
                driver.switch_to.active_element.send_keys(Keys.ENTER)
                print("Выбран пункт 'Кишинёв мун.' для Dishwashers")
                active = driver.switch_to.active_element
                active.send_keys(Keys.TAB)
                active = driver.switch_to.active_element
                print(f"Активный элемент: {active.tag_name} с текстом '{active.text.strip()}', id: '{active.get_attribute('id')}', class: '{active.get_attribute('class')}', 'value': '{active.get_attribute('value')}', 'name': '{active.get_attribute('name')}', 'is_enabled': {active.is_enabled()}, 'is_displayed': {active.is_displayed()}, 'size': {active.size}, 'location': {active.location}")
                pyperclip.copy(price_text)
                active.send_keys(pyperclip.paste())
                print("Выпадающий список для Dishwashers найден и открыт.")
            except Exception as e:
                print("Ошибка при открытии выпадающего списка для Dishwashers:", e)
            try:

                # Открытие списка состояния и выбор опции "Б/у"
                condition_input = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='593-input']"))
                )
                driver.execute_script("arguments[0].click();", condition_input)

                used_option = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.XPATH, "//*[@id='593']//*[@role='option'][.//*[contains(normalize-space(), 'Б/у')]]"))
                )
                print(f"Опция 'Б/у' найдена" )
                driver.execute_script("arguments[0].click();", used_option)

            except Exception as e:
                print("Ошибка Dishwashers:", e)

            try:
                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ru"))
                )
                print("Поле ввода заголовка найдено для Dishwashers")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ro"))
                )
                print("Поле ввода заголовка найдено для Dishwashers")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

            except Exception as e:
                print("Ошибка при вводе заголовка для Dishwashers:", e)

            try:  #  label с текстом 'Добавить фото', id: '', class: 'styles_upload__label___aItL', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': 'None', 'href': 'None', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 80, 'width': 568}, 'location': {'x': 228, 'y': 2406}
                upload_label_ac = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "label[for='upload-photo']"))
                )
                ActionChains(driver).move_to_element(upload_label_ac).perform()
                print("Клик по upload-label через ActionChains для Dishwashers")
                pag.sleep(3)
                ActionChains(driver).send_keys(Keys.DOWN + Keys.ENTER).perform()
                # Навигация для выбора файла
                driver.execute_script("arguments[0].scrollIntoView(true);", upload_label_ac)
                driver.execute_script("arguments[0].click();", upload_label_ac)
                active_element = driver.switch_to.active_element
                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")
                pag.sleep(10)

                pag.press('down')
                pag.press('enter')
                pag.press('down')
                pag.press('enter')
                pag.keyDown('shift')
                pag.press('right', presses=5)
                pag.press('down', presses=2)
                pag.keyUp('shift')
                pag.press('enter')
                pag.keyDown('shift')
                pag.confirm("Are you sure you want to post this listing?")
                pag.sleep(3)

                pag.press('command', presses=1, interval=1)
                driver.switch_to.active_element.send_keys('g')
                pag.press('F')
                pag.keyDown('command')
                pag.press('G')
                pag.keyUp('command')

                pag.typewrite('lfktt')
                pag.keyUp('shift')
                pag.press('enter')
                pag.sleep(3)
                pag.press('esc')
                pag.press('enter')
                pag.sleep(3)

            except Exception as e:
                print("Ошибка при выборе из выпадающего списка для Wash:", e)

                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        else:
            print("Кнопка для Wash не найдена.")
    except Exception as e:
        print("Ошибка в операции для Wash:", e)
        return False
# Функция для обработки объявления для холодильников
def process_refrigerators(title_text, description_text, price_text):
    try:
        pag.confirm("Are you sure you want to post this listing?")
        active_element = driver.switch_to.active_element
        print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        # Then continue with existing posting logic (Активный элемент: a с текстом 'Холодильники', id: '', class: '', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': '', 'href': 'https://999.md/ru/list/household-appliances/refrigerators', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 18, 'width': 237}, 'location': {'x': 219, 'y': 186}) (<a data-testid="breadcrumb-/list/household-appliances/refrigerators" href="/ru/list/household-appliances/refrigerators"><span>Холодильники</span></a>)
        refrigerators_link = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((
                By.XPATH,
                "//a[contains(@href, '/ru/list/household-appliances/refrigerators')]//span[text()='Холодильники']"
            ))
        )
        if refrigerators_link:
            print("Объявление для холодильников выбрано.")
            # First parse the product info
            title_text, price_text, description_text = get_product_info(driver.current_url)
            if not (title_text and price_text and description_text):
                print("Не удалось получить информацию о продукте для Refrigerators")
                return False

            # Get images
            image_urls = get_image_urls(driver.current_url)
            if image_urls:
                print(f'Найдено {len(image_urls)} изображений для Refrigerators')
                directory = os.path.expanduser('~/Downloads/downloaded_images')  # Используем кросс-платформенный путь
                os.makedirs(directory, exist_ok=True)
                for i, img_url in enumerate(image_urls):
                    if not img_url.startswith('http'):
                        base_url = driver.current_url.rsplit('/', 1)[0] + "/"
                        img_url = base_url + img_url
                    filename = os.path.join(directory, f'image_{i + 1}.jpg')
                    download_file(img_url, filename)
            else:
                print('Изображения не найдены для Refrigerators.')
                return False

            url = "https://999.md/ru/add?category=household-appliances&subcategory=household-appliances%2Frefrigerators"
            driver.get(url)
            pag.sleep(2)

            try:
                select_elem = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='7-input']"))
                )
                driver.execute_script("arguments[0].click();", select_elem)
                select_elem.click()
                print("Клик по элементу с data-testid='7-input' выполнен для Refrigerators")
                Kishinev = "Кишинёв мун."
                driver.switch_to.active_element.send_keys(Kishinev)
                driver.switch_to.active_element.send_keys(Keys.ENTER)
                print("Выбран пункт 'Кишинёв мун.' для Refrigerators")

                active = driver.switch_to.active_element
                active.send_keys(Keys.TAB)
                active = driver.switch_to.active_element
                print(f"Активный элемент: {active.tag_name} с текстом '{active.text.strip()}', id: '{active.get_attribute('id')}', class: '{active.get_attribute('class')}', 'value': '{active.get_attribute('value')}', 'name': '{active.get_attribute('name')}', 'is_enabled': {active.is_enabled()}, 'is_displayed': {active.is_displayed()}, 'size': {active.size}, 'location': {active.location}")

                pyperclip.copy(price_text)
                active.send_keys(pyperclip.paste())

                print("Выпадающий список для Refrigerators найден и открыт.")
            except Exception as e:
                print("Ошибка при открытии выпадающего списка для Refrigerators:", e)

            try:

                # Открытие списка и выбор значения "Б/у"
                used_input = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='593-input']"))
                )
                driver.execute_script("arguments[0].click();", used_input)
                used_option = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.XPATH, "//*[@role='option' and normalize-space(.)='Б/у']"))
                )
                print("Опция 'Б/у' найдена")
                driver.execute_script("arguments[0].click();", used_option)
                pag.sleep(1)
                pag.keyDown('shift')
                pag.press('tab')
                pag.keyUp('shift')
                pag.press('down')
                pag.press('down')
                pag.press('down')
                pag.press('down')
                pag.press('enter')

            except Exception as e:
                print("Ошибка Wash:", e)

            try:
                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ru"))
                )
                print("Поле ввода заголовка найдено для Wash")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ro"))
                )
                print("Поле ввода заголовка найдено для Wash")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

            except Exception as e:
                print("Ошибка при вводе заголовка для Wash:", e)

            try:  
                #  label с текстом 'Добавить фото', id: '', class: 'styles_upload__label___aItL', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': 'None', 'href': 'None', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 80, 'width': 568}, 'location': {'x': 228, 'y': 2406}

                upload_label_ac = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "label[for='upload-photo']"))
                )
                ActionChains(driver).move_to_element(upload_label_ac).perform()
                print("Клик по upload-label через ActionChains для Wash")
                pag.sleep(3)
                ActionChains(driver).send_keys(Keys.DOWN + Keys.ENTER).perform()
                # Навигация для выбора файла
                driver.execute_script("arguments[0].scrollIntoView(true);", upload_label_ac)
                driver.execute_script("arguments[0].click();", upload_label_ac)
                pag.confirm("Are you sure you want to post this listing?")
                active_element = driver.switch_to.active_element
                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")
                pag.sleep(3)
                pag.sleep(3)

                pag.press('down')
                pag.press('enter')
                pag.press('down')
                pag.press('enter')
                pag.keyDown('shift')
                pag.press('right', presses=5)
                pag.press('down')
                pag.keyUp('shift')
                pag.press('enter')
                print("\n=== Начинаем тестирование полей ===")
                try:
                    button_xpath = (
                        "//button[@type='button' and "
                        "contains(@class, '__type__primary') and "
                        "contains(@class, '__large') and "
                        "contains(@class, '__full__width')]"
                    )
                    buttons = WebDriverWait(driver, 10).until(
                        EC.presence_of_all_elements_located((By.XPATH, button_xpath))
                    )
                    place_button = next(
                        (button for button in buttons
                         if button.is_displayed() and button.is_enabled()
                         and "Разместить и продолжить" in
                         (button.get_attribute("textContent") or "").strip()),
                        None
                    )
                    if place_button is not None:
                        print("Нажимаем 'Разместить и продолжить'")
                        driver.execute_script("arguments[0].click();", place_button)

                    # После размещения кнопка может не сразу смениться на «Далее».
                    # Даём странице время обновиться и повторно ищем именно эту кнопку.
                    pag.sleep(15)
                    next_button = WebDriverWait(driver, 10).until(
                        EC.element_to_be_clickable((
                            By.XPATH,
                            "//button[@type='button' and normalize-space(.)='Далее']"
                        ))
                    )
                    print("Кнопка 'Далее' найдена и нажата")
                    driver.execute_script("arguments[0].click();", next_button)
                except Exception as e:
                    print(f"Ошибка при нажатии кнопки 'Далее' или 'Разместить и продолжить': {e}")

                # The dropdown is a readonly combobox; use its stable test id
                # instead of the generated CSS class/name.
                select_elem = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((
                        By.CSS_SELECTOR,
                        "input[data-testid='724-input'][role='combobox'][value='']"
                    ))
                )
                driver.execute_script("arguments[0].scrollIntoView({block: 'center'});", select_elem)
                select_elem.click()
                pag.sleep(3)
                pag.sleep(3)
                pag.sleep(3)


            except Exception as e:
                print("Ошибка при выборе из выпадающего списка для Wash:", e)

                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        else:
            print("Кнопка для Wash не найдена.")
    except Exception as e:
        print("Ошибка в операции для Wash:", e)
        return False


def process_stove_oven(title_text, description_text, price_text):
    try:
        pag.confirm("Are you sure you want to post this listing?")
        active_element = driver.switch_to.active_element

        stove_oven_link = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((
                By.XPATH,
                "//a[contains(@href, '/ru/list/household-appliances/stove-oven')]//span[text()='Газовые и электроплиты']"
            ))
        )

        if stove_oven_link:
            print("Объявление для посудомоечных машин выбрано.")
            # First parse the product info
            title_text, price_text, description_text = get_product_info(driver.current_url)

            if not (title_text and price_text and description_text):
                print("Не удалось получить информацию о продукте для `stove-oven`")
                return False

            # Get images
            image_urls = get_image_urls(driver.current_url)
            if image_urls:
                print(f'Найдено {len(image_urls)} изображений для `stove-oven`')
                directory = os.path.expanduser('~/Downloads/downloaded_images')  # Используем кросс-платформенный путь
                os.makedirs(directory, exist_ok=True)
                for i, img_url in enumerate(image_urls):
                    if not img_url.startswith('http'):
                        base_url = driver.current_url.rsplit('/', 1)[0] + "/"
                        img_url = base_url + img_url
                    filename = os.path.join(directory, f'image_{i + 1}.jpg')
                    download_file(img_url, filename)
            else:
                print('Изображения не найдены для `stove-oven`.')
                return False

            url = "https://999.md/ru/add?category=household-appliances&subcategory=household-appliances%2Fstove-oven"
            driver.get(url)
            pag.sleep(2)

            try:

                select_elem = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='7-input']"))
                )

                driver.execute_script("arguments[0].click();", select_elem)
                select_elem.click()
                print("Клик по элементу с data-testid='7-input' выполнен для `stove-oven`")
                Kishinev = "Кишинёв мун."
                driver.switch_to.active_element.send_keys(Kishinev)
                driver.switch_to.active_element.send_keys(Keys.ENTER)
                print("Выбран пункт 'Кишинёв мун.' для `stove-oven`")

                active = driver.switch_to.active_element
                active.send_keys(Keys.TAB)
                active = driver.switch_to.active_element
                pyperclip.copy(price_text)
                active.send_keys(pyperclip.paste())
                print("Выпадающий список для `stove-oven` найден и открыт.")
            except Exception as e:
                print("Ошибка при открытии выпадающего списка для `stove-oven`:", e)
            try:
                # Поиск и выбор опции "Б/у"
                used_option = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.XPATH, "//div[@role='option']//span[contains(text(), 'Б/у')]"))
                )
                print(f"Опция 'Б/у' найдена")
                driver.execute_script("arguments[0].click();", used_option)
                pag.sleep(1)
                pag.keyDown('shift')
                pag.press('tab')
                pag.keyUp('shift')
                pag.press('down')
                pag.press('down')
                pag.press('down')
                pag.press('down')
                pag.press('enter')
            except Exception as e:
                print("Ошибка `stove-oven`:", e)
            try:
                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ru"))
                )
                print("Поле ввода заголовка найдено для `stove-oven`")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

                title_input = WebDriverWait(driver, 50).until(
                    EC.element_to_be_clickable((By.ID, "12.ro"))
                )
                print("Поле ввода заголовка найдено для `stove-oven`")
                driver.execute_script("arguments[0].click();", title_input)
                title_input.send_keys(title_text)
                pyperclip.copy(description_text)
                pag.press('tab')
                pag.press('tab')

                driver.switch_to.active_element.send_keys(pyperclip.paste())
                pag.sleep(2)

            except Exception as e:
                print("Ошибка при вводе заголовка для `stove-oven`:", e)

            try:  #  label с текстом 'Добавить фото', id: '', class: 'styles_upload__label___aItL', xpath: 'None', css: 'None', 'data-test-id': 'None', 'value': 'None', 'name': 'None', 'href': 'None', 'is_enabled': True, 'is_displayed': True, 'is_selected': False, 'size': {'height': 80, 'width': 568}, 'location': {'x': 228, 'y': 2406}
                upload_label_ac = WebDriverWait(driver, 10).until(
                    EC.element_to_be_clickable((By.CSS_SELECTOR, "label[for='upload-photo']"))
                )
                ActionChains(driver).move_to_element(upload_label_ac).perform()
                print("Клик по upload-label через ActionChains для `stove-oven`")
                pag.sleep(3)
                ActionChains(driver).send_keys(Keys.DOWN + Keys.ENTER).perform()
                # Навигация для выбора файла
                driver.execute_script("arguments[0].scrollIntoView(true);", upload_label_ac)
                driver.execute_script("arguments[0].click();", upload_label_ac)
                pag.confirm("Are you sure you want to post this listing?")
                active_element = driver.switch_to.active_element
                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")
                pag.sleep(10)

                pag.press('down')
                pag.press('enter')
                pag.sleep(5)
                pag.press('down')
                pag.press('enter')
                pag.sleep(5)
                pag.keyDown('shift')
                pag.press('right', presses=5)
                pag.press('down')
                pag.keyUp('shift')
                pag.press('enter')
                pag.sleep(15)

                pag.press('command', presses=1, interval=1)
                driver.switch_to.active_element.send_keys('g')
                pag.press('F')
                pag.keyDown('command')
                pag.press('G')
                pag.keyUp('command')

                pag.typewrite('lfktt')
                pag.keyUp('shift')
                pag.press('enter')
                pag.sleep(9)
                pag.press('esc')
                pag.press('enter')
                pag.sleep(3)

                try:
                    print("\n=== Тест кнопки 'Далее' ===")
                    next_button = WebDriverWait(driver, 10).until(
                        EC.element_to_be_clickable((
                            By.XPATH,
                            "//button[@type='button' and normalize-space()='Далее']"
                        ))
                    )
                    print(
                        f"Кнопка 'Далее' найдена: {next_button.tag_name}, "
                        f"class: '{next_button.get_attribute('class')}', "
                        f"text: '{next_button.text.strip()}'"
                    )
                    driver.execute_script("arguments[0].click();", next_button)
                    print("Кнопка 'Далее' нажата")
                    print("=== Завершено тестирование кнопки 'Далее' ===\n")
                except Exception as e:
                    print(f"Ошибка при тестировании кнопки 'Далее': {e}")
                pag.sleep(15)

            except Exception as e:
                print("Ошибка при выборе из выпадающего списка для `stove-oven`:", e)

                print(f"Активный элемент: {active_element.tag_name} с текстом '{active_element.text.strip()}', id: '{active_element.get_attribute('id')}', class: '{active_element.get_attribute('class')}', xpath: '{active_element.get_attribute('xpath')}', css: '{active_element.get_attribute('css')}', 'data-test-id': '{active_element.get_attribute('data-test-id')}', 'value': '{active_element.get_attribute('value')}', 'name': '{active_element.get_attribute('name')}', 'href': '{active_element.get_attribute('href')}', 'is_enabled': {active_element.is_enabled()}, 'is_displayed': {active_element.is_displayed()}, 'is_selected': {active_element.is_selected()}, 'size': {active_element.size}, 'location': {active_element.location}")

        else:
            print("Кнопка для `stove-oven` не найдена.")
    except Exception as e:
        print("Ошибка в операции для Wash:", e)
        return False

try:
    # Получаем текст из буфера обмена для вставки
    clipboard_text = pyperclip.paste()
    # Переходим на страницу логина
    pag.sleep(2)
    driver.get("https://v2.simpalsid.com/sid/ru/user/login")
    username_input = WebDriverWait(driver, 10).until(
        EC.presence_of_element_located((By.CSS_SELECTOR, "input[placeholder='Введите логин или e-mail']"))
    )
    username_input.send_keys(API)
    password_input = WebDriverWait(driver, 10).until(
        EC.presence_of_element_located((By.CSS_SELECTOR, "input[placeholder='Введите от 8 символов']"))
    )
    password_input.send_keys(KEY)
    pag.sleep(4)
    login_button = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable((By.CSS_SELECTOR, "button.Button_solid__gEcaH"))
    )
    pag.sleep(4)
    pag.press('enter')

    login_button.click()
    pag.press('enter')
    driver.execute_script("arguments[0].click();", login_button)
    link = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable((By.CSS_SELECTOR, "a.styles_redirectBtn__o_7FD"))
    )
    pag.sleep(4)
    pag.press('enter')

    link.click()
    pag.press('enter')

    WebDriverWait(driver, 20).until(EC.url_contains("999.md"))

    profile_url = "https://999.md/ru/profile/EgorCeban"
    driver.get(profile_url)
    time.sleep(10)  # Небольшая пауза перед принятием alert
    driver.execute_script("alert('Пожалуйста, нажмите OK для продолжения')")
    # Wait for alert to be present and accept it

    alert = WebDriverWait(driver, 2000).until(EC.alert_is_present())

    if alert:
        time.sleep(1)  # Небольшая пауза перед принятием alert
        alert.accept()

    else:
        time.sleep(1)  # Небольшая пауза перед принятием alert
        print("Alert не появился")

except Exception as e:
    print("Ошибка при логине:", e)
    print("Current URL:", driver.current_url)
# Создаём цикл для чередования объявлений
def main():
    advertisement_cycle = itertools.cycle([
        "washing", "refrigerators", "stove_oven", "microwaves", "steam_cookers",
        "dishwashers", "coffee_machines", "stereo_components", "acoustics_columns"
    ])
    first_run = True
    while True:
        ad_type = next(advertisement_cycle)
        print(f"Запуск цикла для: {ad_type}")
        
        # Remove parsing code from here since it's now in process_* functions
        if ad_type == "washing" and first_run:
            if process_washing(None, None, None):  # Pass None since function will get its own data
                first_run = False
            continue
        elif ad_type == "refrigerators":
            process_refrigerators(None, None, None)

        elif ad_type == "stove_oven":
            process_stove_oven(None, None, None)

        elif ad_type == "dishwashers":
            process_dishwashers(None, None, None)

        else:
            print("Неизвестный тип объявления")
        pag.sleep(0.01)

if __name__ == "__main__":
    main()
