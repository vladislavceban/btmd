"""Фрагменты заполнения производителя, состояния, цены и загрузки фото."""

import pyperclip
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait


def fill_price(driver, price_text):
    select_elem = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable((By.CSS_SELECTOR, "input[data-testid='7-input']"))
    )
    driver.execute_script("arguments[0].click();", select_elem)
    select_elem.click()
    driver.switch_to.active_element.send_keys("Кишинёв мун.")
    driver.switch_to.active_element.send_keys(Keys.ENTER)

    active = driver.switch_to.active_element
    active.send_keys(Keys.TAB)
    active = driver.switch_to.active_element
    pyperclip.copy(price_text)
    active.send_keys(pyperclip.paste())


def select_used_condition(driver):
    condition_input = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable(
            (By.CSS_SELECTOR, "input[data-testid='593-input']")
        )
    )
    driver.execute_script("arguments[0].click();", condition_input)

    used_option = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable(
            (
                By.XPATH,
                "//*[@id='593']//*[@role='option']"
                "[.//*[contains(normalize-space(), 'Б/у')]]",
            )
        )
    )
    driver.execute_script("arguments[0].click();", used_option)


def open_manufacturer_dropdown(driver):
    manufacturer_input = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable(
            (
                By.CSS_SELECTOR,
                "input[data-testid='724-input'][role='combobox'][value='']",
            )
        )
    )
    driver.execute_script(
        "arguments[0].scrollIntoView({block: 'center'});",
        manufacturer_input,
    )
    manufacturer_input.click()
    return manufacturer_input


def open_photo_uploader(driver):
    upload_label = WebDriverWait(driver, 10).until(
        EC.element_to_be_clickable(
            (By.CSS_SELECTOR, "label[for='upload-photo']")
        )
    )
    ActionChains(driver).move_to_element(upload_label).perform()
    driver.execute_script("arguments[0].scrollIntoView(true);", upload_label)
    driver.execute_script("arguments[0].click();", upload_label)
    return upload_label
