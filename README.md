import os
import json
import customtkinter as ctk
from tkinter import messagebox
from PIL import Image, ImageDraw, ImageFont
import pymem
import pymem.process
import win32gui
import win32con
import time
import imgui
from imgui.integrations.glfw import GlfwRenderer
import glfw
import OpenGL.GL as gl
import requests
import threading
import sys
from queue import Queue
import win32api
import random
import re
import math
from io import BytesIO

# Глобальные переменные
settings = {
    'esp_rendering': False,
    'esp_mode': False,
    'line_rendering': False,
    'hp_bar_rendering': False,
    'head_hitbox_rendering': False,
    'skeleton_rendering': False,
    'show_names': False,
    'show_weapons': False,
    'enemy_color': (1.0, 0.0, 0.0),
    'ally_color': (0.0, 1.0, 0.0),
    'head_hitbox_color': (1.0, 1.0, 0.0),
    'skeleton_color': (1.0, 0.0, 1.0),
    'running': True,
    'update_settings': False,
    'trigger_bot_enabled': False,
    'trigger_bot_min_delay': 50,
    'trigger_bot_random_delay': 100,
    'trigger_attack_all': False,
    'fov_changer_enabled': False,
    'fov_value': 90,
    'aimbot_enabled': False,
    'aimbot_target': 0,
    'aimbot_fov': 100,
    'aimbot_smoothness': 10,
    'noflash_enabled': False,
    'noflash_intensity': 0.0,
    'noflash_use_slider': False,
    'hp_position': 'top',
    'name_position': 'top',
    'weapon_position': 'bottom',
}

settings_queue = Queue()
trigger_bot_running = False
trigger_bot_thread = None
stop_trigger_event = None
fov_changer_running = False
fov_changer_thread = None
stop_fov_event = None
noflash_running = False
noflash_thread = None
stop_noflash_event = None

CONFIGS_DIR = "C:/Xn"
if not os.path.exists(CONFIGS_DIR):
    os.makedirs(CONFIGS_DIR)

FONT_PATH = "s.ttf"

class TriggerBot:
    def __init__(self, stop_event, pm, client):
        self.stop_event = stop_event
        self.pm = pm
        self.client = client
        self.attack_all = settings['trigger_attack_all']
        self.offsets = self.get_offsets()
        self.update_settings()

    def update_settings(self):
        self.min_delay = settings['trigger_bot_min_delay']
        self.random_delay = settings['trigger_bot_random_delay']
        self.attack_all = settings['trigger_attack_all']

    def get_offsets(self):
        try:
            offsets = requests.get('https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/offsets.json').json()
            client_dll = requests.get('https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/client_dll.json').json()

            return {
                'dwEntityList': offsets['client.dll']['dwEntityList'],
                'dwLocalPlayerPawn': offsets['client.dll']['dwLocalPlayerPawn'],
                'm_iTeamNum': client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_iTeamNum'],
                'm_iHealth': client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_iHealth'],
                'm_iIDEntIndex': client_dll['client.dll']['classes']['C_CSPlayerPawnBase']['fields']['m_iIDEntIndex']
            }
        except Exception as e:
            print(f"TriggerBot: Ошибка получения оффсетов: {e}")
            return None
    
    def run(self):
        global trigger_bot_running
        
        if not self.offsets:
            print("TriggerBot: Не удалось получить оффсеты, работа невозможна")
            trigger_bot_running = False
            return
            
        print("TriggerBot: Запущен")
        trigger_bot_running = True
        
        while not self.stop_event.is_set():
            self.update_settings()
            try:
                player = self.pm.read_longlong(self.client + self.offsets['dwLocalPlayerPawn'])
                if not player:
                    time.sleep(0.1)
                    continue
                
                entityId = self.pm.read_int(player + self.offsets['m_iIDEntIndex'])
                
                if entityId > 0:
                    entList = self.pm.read_longlong(self.client + self.offsets['dwEntityList'])
                    if not entList:
                        continue
                    
                    entEntry = self.pm.read_longlong(entList + 0x8 * (entityId >> 9) + 0x10)
                    if not entEntry:
                        continue
                    
                    entity = self.pm.read_longlong(entEntry + 120 * (entityId & 0x1FF))
                    if not entity:
                        continue
                    
                    entityTeam = self.pm.read_int(entity + self.offsets['m_iTeamNum'])
                    playerTeam = self.pm.read_int(player + self.offsets['m_iTeamNum'])
                    
                    if self.attack_all or entityTeam != playerTeam:
                        entityHp = self.pm.read_int(entity + self.offsets['m_iHealth'])
                        
                        if entityHp > 0:
                            sleep_in = random.randint(self.min_delay, self.min_delay + self.random_delay)
                            time.sleep(sleep_in / 1000)
                            win32api.mouse_event(win32con.MOUSEEVENTF_LEFTDOWN, 0, 0)
                            sleep_out = random.randint(self.min_delay, self.min_delay + self.random_delay)
                            time.sleep(sleep_out / 1000)
                            win32api.mouse_event(win32con.MOUSEEVENTF_LEFTUP, 0, 0)
            except Exception as e:
                pass
            
            time.sleep(0.01)
        
        print("TriggerBot: Остановлен")
        trigger_bot_running = False

class FOVChanger:
    def __init__(self, stop_event, pm):
        self.stop_event = stop_event
        self.pm = pm
        self.fov_value = settings['fov_value']
        self.offsets = self.get_offsets()
    
    def get_offsets(self):
        try:
            offsets_url = "https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/offsets.hpp"
            client_url = "https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/client_dll.hpp"
            
            offsets_content = requests.get(offsets_url).text
            client_content = requests.get(client_url).text
            
            dwLocalPlayerController = self.parse_offset(offsets_content, "dwLocalPlayerController")
            m_iDesiredFOV = self.parse_offset(client_content, "m_iDesiredFOV")
            
            return {
                'dwLocalPlayerController': dwLocalPlayerController,
                'm_iDesiredFOV': m_iDesiredFOV
            }
        except Exception as e:
            print(f"FOVChanger: Ошибка получения оффсетов: {e}")
            return None
    
    def parse_offset(self, content, offset_name):
        pattern = re.compile(rf'{offset_name}\s*=\s*0x([0-9A-Fa-f]+)')
        match = pattern.search(content)
        if match:
            return int(match.group(1), 16)
        else:
            raise ValueError(f"Offset {offset_name} not found")
    
    def run(self):
        global fov_changer_running
        
        if not self.offsets:
            print("FOVChanger: Не удалось получить оффсеты, работа невозможна")
            fov_changer_running = False
            return
            
        print("FOVChanger: Запущен")
        fov_changer_running = True
        
        client = pymem.process.module_from_name(self.pm.process_handle, "client.dll")
        
        while not self.stop_event.is_set():
            try:
                self.fov_value = settings['fov_value']
                dwLocalPlayerController = self.pm.read_longlong(client.lpBaseOfDll + self.offsets['dwLocalPlayerController'])
                if dwLocalPlayerController:
                    self.pm.write_int(dwLocalPlayerController + self.offsets['m_iDesiredFOV'], self.fov_value)
            except Exception as e:
                pass
            
            time.sleep(0.5)
        
        print("FOVChanger: Остановлен")
        fov_changer_running = False

class NoFlash:
    def __init__(self, stop_event, pm, client, offsets):
        self.stop_event = stop_event
        self.pm = pm
        self.client = client
        self.offsets = offsets
        self.intensity = settings['noflash_intensity']

    def update_settings(self):
        self.intensity = settings['noflash_intensity']

    def run(self):
        global noflash_running
        print("NoFlash: Запущен")
        noflash_running = True
        
        while not self.stop_event.is_set():
            self.update_settings()
            try:
                local_player_pawn = self.pm.read_longlong(self.client + self.offsets['dwLocalPlayerPawn'])
                if local_player_pawn:
                    self.pm.write_float(local_player_pawn + self.offsets['m_flFlashMaxAlpha'], self.intensity)
            except:
                pass
            time.sleep(0.01)
        
        print("NoFlash: Остановлен")
        noflash_running = False

def hex_to_rgb(hex_color):
    hex_color = hex_color.lstrip('#')
    return tuple(int(hex_color[i:i+2], 16) / 255.0 for i in (0, 2, 4))

def update_settings_from_queue():
    while not settings_queue.empty():
        new_settings = settings_queue.get()
        settings.update(new_settings)

def save_config(config_name, config_data):
    try:
        config_path = os.path.join(CONFIGS_DIR, f"{config_name}.json")
        with open(config_path, 'w') as f:
            json.dump(config_data, f, indent=4)
        return True
    except Exception as e:
        print(f"Ошибка сохранения конфига: {e}")
        return False

def load_config(config_path):
    try:
        with open(config_path, 'r') as f:
            return json.load(f)
    except Exception as e:
        print(f"Ошибка загрузки конфига: {e}")
        return None

def get_available_configs():
    configs = []
    if os.path.exists(CONFIGS_DIR):
        for file in os.listdir(CONFIGS_DIR):
            if file.endswith(".json"):
                configs.append(file[:-5])
    return sorted(configs)

class App(ctk.CTk):
    def __init__(self):
        super().__init__()
        self.title("XNight ")
        self.geometry("1000x700")
        
        # URL иконок из интернета
        self.icon_urls = {
            "visuals": "https://i.postimg.cc/7hdCWMpJ/visuals.png",
            "aimbot": "https://i.postimg.cc/jq6KLh88/aimbot.png",
            "trigger": "https://i.postimg.cc/xd3z1mbB/trigger.png",
            "configs": "https://i.postimg.cc/GpCDRK9k/configs.png",
            "save": "https://i.postimg.cc/DwsGRHfv/save-cfg.png"
        }
        
        # Загрузка иконок в фоновом режиме
        self.tab_icons = {}
        self.load_icons_async()
        
        # Создаем временные заглушки для иконок
        self.create_placeholder_icons()
        
        # Основной интерфейс
        self.setup_ui()
        
        # Запуск основного скрипта в отдельном потоке
        threading.Thread(target=self.start_main_script, daemon=True).start()
        
    def load_icons_async(self):
        """Загрузка иконок в фоновом потоке"""
        def load_icons():
            for name, url in self.icon_urls.items():
                try:
                    response = requests.get(url, timeout=5)
                    img = Image.open(BytesIO(response.content))
                    img = img.resize((1000, 1000), Image.LANCZOS)
                    self.tab_icons[name] = ctk.CTkImage(img)
                    
                    # Обновляем интерфейс после загрузки
                    self.after(100, self.update_buttons)
                except Exception as e:
                    print(f"Ошибка загрузки иконки {name}: {e}")
        
        threading.Thread(target=load_icons, daemon=True).start()
    
    def create_placeholder_icons(self):
        """Создание временных иконок-заглушек"""
        for name in self.icon_urls.keys():
            img = Image.new('RGB', (1000, 1000), '#1a1a1a')
            draw = ImageDraw.Draw(img)
            draw.text((20, 25), name[:1].upper(), fill='white')
            self.tab_icons[name] = ctk.CTkImage(img)
    
    def update_buttons(self):
        """Обновление кнопок после загрузки иконок"""
        if hasattr(self, 'visuals_btn'):
            self.visuals_btn.configure(image=self.tab_icons["visuals"])
        if hasattr(self, 'aimbot_btn'):
            self.aimbot_btn.configure(image=self.tab_icons["aimbot"])
        if hasattr(self, 'trigger_btn'):
            self.trigger_btn.configure(image=self.tab_icons["trigger"])
        if hasattr(self, 'configs_btn'):
            self.configs_btn.configure(image=self.tab_icons["configs"])
        if hasattr(self, 'save_btn'):
            self.save_btn.configure(image=self.tab_icons["save"])
    
    def setup_ui(self):
        """Настройка основного интерфейса с кнопками-вкладками слева"""
        # Главный контейнер
        main_frame = ctk.CTkFrame(self)
        main_frame.pack(fill="both", expand=True, padx=10, pady=10)
        
        # Фрейм для кнопок переключения вкладок
        buttons_frame = ctk.CTkFrame(main_frame, width=100)
        buttons_frame.pack(side="left", fill="y", padx=5, pady=5)
        
        # Кнопки для переключения вкладок
        self.visuals_btn = ctk.CTkButton(
            buttons_frame,
            text="",
            image=self.tab_icons["visuals"],
            width=80,
            height=80,
            fg_color="transparent",
            command=lambda: self.show_tab("visuals")
        )
        self.visuals_btn.pack(pady=5)
        
        self.aimbot_btn = ctk.CTkButton(
            buttons_frame,
            text="",
            image=self.tab_icons["aimbot"],
            width=75,
            height=65,
            fg_color="transparent",
            command=lambda: self.show_tab("aimbot")
        )
        self.aimbot_btn.pack(pady=5)
        
        self.trigger_btn = ctk.CTkButton(
            buttons_frame,
            text="",
            image=self.tab_icons["trigger"],
            width=75,
            height=65,
            fg_color="transparent",
            command=lambda: self.show_tab("trigger")
        )
        self.trigger_btn.pack(pady=5)
        
        self.configs_btn = ctk.CTkButton(
            buttons_frame,
            text="",
            image=self.tab_icons["configs"],
            width=75,
            height=65,
            fg_color="transparent",
            command=lambda: self.show_tab("configs")
        )
        self.configs_btn.pack(pady=5)
        
        # Фрейм для содержимого вкладок
        self.content_frame = ctk.CTkFrame(main_frame)
        self.content_frame.pack(side="right", fill="both", expand=True, padx=5, pady=5)
        
        # Создаем фреймы для каждой вкладки
        self.tabs = {
            "visuals": ctk.CTkScrollableFrame(self.content_frame),
            "aimbot": ctk.CTkScrollableFrame(self.content_frame),
            "trigger": ctk.CTkScrollableFrame(self.content_frame),
            "configs": ctk.CTkScrollableFrame(self.content_frame)
        }
        
        # Настройка содержимого вкладок
        self.setup_visuals_tab()
        self.setup_aimbot_tab()
        self.setup_trigger_tab()
        self.setup_configs_tab()
        
        # Кнопка сохранения
        self.save_btn = ctk.CTkButton(
            buttons_frame,
             text="",
             image=self.tab_icons["save"],
    width=75,
    height=65,
    fg_color="transparent",
    command=self.save_current_config  # Changed to match existing method
)
        self.save_btn.pack(side="bottom", pady=10)
        
        # Показываем вкладку по умолчанию
        self.show_tab("visuals")
    
    def show_tab(self, tab_name):
        """Показывает выбранную вкладку"""
        for tab in self.tabs.values():
            tab.pack_forget()
        self.tabs[tab_name].pack(fill="both", expand=True)
    
    def setup_visuals_tab(self):
        """Настройка вкладки Visuals"""
        frame = self.tabs["visuals"]
        
        # ESP
        esp_frame = ctk.CTkFrame(frame)
        esp_frame.pack(fill="x", pady=5)
        
        ctk.CTkLabel(esp_frame, text="ESP").pack(anchor="w")
        
        self.esp_switch = ctk.CTkSwitch(
            esp_frame,
            text="Включить ESP",
            command=self.update_settings
        )
        self.esp_switch.pack(pady=5, anchor="w")
        
        self.esp_mode_switch = ctk.CTkSwitch(
            esp_frame,
            text="Показывать союзников",
            command=self.update_settings
        )
        self.esp_mode_switch.pack(pady=5, anchor="w")
        
        self.line_switch = ctk.CTkSwitch(
            esp_frame,
            text="Линии к врагам",
            command=self.update_settings
        )
        self.line_switch.pack(pady=5, anchor="w")
        
        self.hp_bar_switch = ctk.CTkSwitch(
            esp_frame,
            text="Полоски HP",
            command=self.update_settings
        )
        self.hp_bar_switch.pack(pady=5, anchor="w")
        
        self.head_hitbox_switch = ctk.CTkSwitch(
            esp_frame,
            text="Хитбоксы головы",
            command=self.update_settings
        )
        self.head_hitbox_switch.pack(pady=5, anchor="w")
        
        self.skeleton_switch = ctk.CTkSwitch(
            esp_frame,
            text="Скелетоны",
            command=self.update_settings
        )
        self.skeleton_switch.pack(pady=5, anchor="w")
        
        self.show_names_switch = ctk.CTkSwitch(
            esp_frame,
            text="Показывать имена",
            command=self.update_settings
        )
        self.show_names_switch.pack(pady=5, anchor="w")
        
        self.show_weapons_switch = ctk.CTkSwitch(
            esp_frame,
            text="Показывать оружие",
            command=self.update_settings
        )
        self.show_weapons_switch.pack(pady=5, anchor="w")
        
        # Позиции
        ctk.CTkLabel(esp_frame, text="Позиция HP:").pack(anchor="w", pady=(10, 0))
        self.hp_pos_combo = ctk.CTkComboBox(
            esp_frame, 
            values=["Сверху", "Снизу", "Слева", "Справа"],
            command=self.update_settings
        )
        self.hp_pos_combo.set("Сверху")
        self.hp_pos_combo.pack(fill="x", pady=5)
        
        ctk.CTkLabel(esp_frame, text="Позиция имени:").pack(anchor="w", pady=(10, 0))
        self.name_pos_combo = ctk.CTkComboBox(
            esp_frame, 
            values=["Сверху", "Снизу"],
            command=self.update_settings
        )
        self.name_pos_combo.set("Сверху")
        self.name_pos_combo.pack(fill="x", pady=5)
        
        ctk.CTkLabel(esp_frame, text="Позиция оружия:").pack(anchor="w", pady=(10, 0))
        self.weapon_pos_combo = ctk.CTkComboBox(
            esp_frame, 
            values=["Сверху", "Снизу", "Слева", "Справа"],
            command=self.update_settings
        )
        self.weapon_pos_combo.set("Снизу")
        self.weapon_pos_combo.pack(fill="x", pady=5)
        
        # FOV
        fov_frame = ctk.CTkFrame(frame)
        fov_frame.pack(fill="x", pady=5)
        
        ctk.CTkLabel(fov_frame, text="FOV Changer").pack(anchor="w")
        
        self.fov_switch = ctk.CTkSwitch(
            fov_frame,
            text="Включить FOV Changer",
            command=self.update_settings
        )
        self.fov_switch.pack(pady=5, anchor="w")
        
        self.fov_slider = ctk.CTkSlider(
            fov_frame,
            from_=60,
            to=150,
            command=lambda v: self.update_settings()
        )
        self.fov_slider.set(90)
        self.fov_slider.pack(fill="x", pady=5)
        
        # Anti-Flash
        noflash_frame = ctk.CTkFrame(frame)
        noflash_frame.pack(fill="x", pady=5)
        
        ctk.CTkLabel(noflash_frame, text="Anti-Flash").pack(anchor="w")
        
        self.noflash_switch = ctk.CTkSwitch(
            noflash_frame,
            text="Включить Anti-Flash",
            command=self.update_settings
        )
        self.noflash_switch.pack(pady=5, anchor="w")
        
        self.noflash_slider_switch = ctk.CTkSwitch(
            noflash_frame,
            text="Использовать слайдер",
            command=self.toggle_noflash_input
        )
        self.noflash_slider_switch.pack(pady=5, anchor="w")
        self.noflash_slider_switch.select()
        
        # Контейнер для ручного ввода
        self.noflash_manual_frame = ctk.CTkFrame(noflash_frame)
        
        ctk.CTkLabel(self.noflash_manual_frame, text="Интенсивность (0.0-1.0):").pack(side="left")
        
        self.noflash_entry = ctk.CTkEntry(
            self.noflash_manual_frame,
            width=60
        )
        self.noflash_entry.insert(0, "0.0")
        self.noflash_entry.pack(side="left", padx=5)
        
        self.noflash_apply_btn = ctk.CTkButton(
            self.noflash_manual_frame,
            text="Применить",
            width=80,
            command=self.update_noflash_from_entry
        )
        self.noflash_apply_btn.pack(side="left")
        
        # Контейнер для слайдера
        self.noflash_slider_frame = ctk.CTkFrame(noflash_frame)
        
        self.noflash_slider = ctk.CTkSlider(
            self.noflash_slider_frame,
            from_=0.0,
            to=1.0,
            command=lambda v: self.update_settings()
        )
        self.noflash_slider.set(0.0)
        self.noflash_slider.pack(side="left", fill="x", expand=True, padx=5)
        
        self.noflash_value_label = ctk.CTkLabel(
            self.noflash_slider_frame,
            text="0.00"
        )
        self.noflash_value_label.pack(side="left", padx=5)
        
        # Показываем слайдер по умолчанию
        self.noflash_slider_frame.pack(fill="x", pady=5)
        
        # Colors
        colors_frame = ctk.CTkFrame(frame)
        colors_frame.pack(fill="x", pady=5)
        
        ctk.CTkLabel(colors_frame, text="Цвета").pack(anchor="w")
        
        ctk.CTkLabel(colors_frame, text="Цвет врагов (HEX):").pack(anchor="w", pady=(10, 0))
        self.enemy_color_entry = ctk.CTkEntry(colors_frame)
        self.enemy_color_entry.insert(0, "FF0000")
        self.enemy_color_entry.pack(fill="x", pady=5)
        
        ctk.CTkLabel(colors_frame, text="Цвет союзников (HEX):").pack(anchor="w", pady=(10, 0))
        self.ally_color_entry = ctk.CTkEntry(colors_frame)
        self.ally_color_entry.insert(0, "00FF00")
        self.ally_color_entry.pack(fill="x", pady=5)
        
        ctk.CTkLabel(colors_frame, text="Цвет хитбокса (HEX):").pack(anchor="w", pady=(10, 0))
        self.head_hitbox_entry = ctk.CTkEntry(colors_frame)
        self.head_hitbox_entry.insert(0, "FFFF00")
        self.head_hitbox_entry.pack(fill="x", pady=5)
        
        ctk.CTkLabel(colors_frame, text="Цвет скелетона (HEX):").pack(anchor="w", pady=(10, 0))
        self.skeleton_color_entry = ctk.CTkEntry(colors_frame)
        self.skeleton_color_entry.insert(0, "FF00FF")
        self.skeleton_color_entry.pack(fill="x", pady=5)
    
    def setup_aimbot_tab(self):
        """Настройка вкладки Aimbot"""
        frame = self.tabs["aimbot"]
        
        self.aimbot_switch = ctk.CTkSwitch(
            frame, 
            text="Включить Aimbot",
            command=self.update_settings
        )
        self.aimbot_switch.pack(pady=5, anchor="w")
        
        ctk.CTkLabel(frame, text="Цель:").pack(anchor="w", pady=(10, 0))
        self.aimbot_target_combo = ctk.CTkComboBox(
            frame, 
            values=["Голова", "Тело"],
            command=self.update_settings
        )
        self.aimbot_target_combo.set("Голова")
        self.aimbot_target_combo.pack(fill="x", pady=5)
        
        ctk.CTkLabel(frame, text="FOV (радиус захвата):").pack(anchor="w", pady=(10, 0))
        self.aimbot_fov_slider = ctk.CTkSlider(
            frame, 
            from_=10, 
            to=500,
            command=lambda v: self.update_settings()
        )
        self.aimbot_fov_slider.set(100)
        self.aimbot_fov_slider.pack(fill="x", pady=5)
        
        ctk.CTkLabel(frame, text="Плавность прицеливания:").pack(anchor="w", pady=(10, 0))
        self.aimbot_smooth_slider = ctk.CTkSlider(
            frame, 
            from_=1, 
            to=30,
            command=lambda v: self.update_settings()
        )
        self.aimbot_smooth_slider.set(10)
        self.aimbot_smooth_slider.pack(fill="x", pady=5)
    
    def setup_trigger_tab(self):
        """Настройка вкладки Trigger Bot"""
        frame = self.tabs["trigger"]
        
        self.trigger_switch = ctk.CTkSwitch(
            frame, 
            text="Включить Trigger Bot",
            command=self.update_settings
        )
        self.trigger_switch.pack(pady=5, anchor="w")
        
        self.trigger_attack_all_switch = ctk.CTkSwitch(
            frame,
            text="Стрелять по союзникам",
            command=self.update_settings
        )
        self.trigger_attack_all_switch.pack(pady=5, anchor="w")
        
        ctk.CTkLabel(frame, text="Минимальная задержка (мс):").pack(anchor="w", pady=(10, 0))
        self.min_delay_slider = ctk.CTkSlider(
            frame, 
            from_=0, 
            to=500,
            command=lambda v: self.update_settings()
        )
        self.min_delay_slider.set(50)
        self.min_delay_slider.pack(fill="x", pady=5)
        
        ctk.CTkLabel(frame, text="Случайная задержка (мс):").pack(anchor="w", pady=(10, 0))
        self.random_delay_slider = ctk.CTkSlider(
            frame, 
            from_=0, 
            to=500,
            command=lambda v: self.update_settings()
        )
        self.random_delay_slider.set(100)
        self.random_delay_slider.pack(fill="x", pady=5)
    
    def setup_configs_tab(self):
        """Настройка вкладки Configs"""
        frame = self.tabs["configs"]
        
        self.config_list_frame = ctk.CTkScrollableFrame(frame, height=300)
        self.config_list_frame.pack(fill="both", expand=True, pady=10)
        
        self.refresh_config_list()
        
        # Кнопка сохранения текущего конфига
        self.save_config_btn = ctk.CTkButton(
            frame,
            text="Сохранить текущие настройки",
            command=self.save_current_config
        )
        self.save_config_btn.pack(fill="x", pady=10)
    
    def toggle_noflash_input(self):
        """Переключение между слайдером и ручным вводом для Anti-Flash"""
        if self.noflash_slider_switch.get():
            self.noflash_manual_frame.pack_forget()
            self.noflash_slider_frame.pack(fill="x", pady=5)
        else:
            self.noflash_slider_frame.pack_forget()
            self.noflash_manual_frame.pack(fill="x", pady=5)
        
        self.update_settings()
    
    def update_noflash_from_entry(self):
        """Обновление значения Anti-Flash из поля ввода"""
        try:
            value = float(self.noflash_entry.get())
            if 0.0 <= value <= 1.0:
                self.noflash_slider.set(value)
                self.noflash_value_label.configure(text=f"{value:.2f}")
                self.update_settings()
        except ValueError:
            messagebox.showerror("Ошибка", "Введите число от 0.0 до 1.0")
    
    def refresh_config_list(self):
        """Обновление списка конфигов"""
        for widget in self.config_list_frame.winfo_children():
            widget.destroy()
        
        configs = get_available_configs()
        
        if not configs:
            ctk.CTkLabel(self.config_list_frame, text="Нет доступных конфигов").pack(pady=10)
            return
        
        for config in configs:
            config_frame = ctk.CTkFrame(self.config_list_frame)
            config_frame.pack(fill="x", pady=3)
            
            ctk.CTkLabel(config_frame, text=config).pack(side="left", padx=10)
            
            ctk.CTkButton(
                config_frame,
                text="Активировать",
                width=100,
                command=lambda c=config: self.activate_config(c)
            ).pack(side="right", padx=5)
    
    def save_current_config(self):
        """Сохранение текущего конфига"""
        dialog = ctk.CTkInputDialog(text="Введите имя конфига:", title="Сохранение конфига")
        config_name = dialog.get_input()
        
        if not config_name:
            return
        
        config_data = {
            'settings': self.get_current_settings(),
            'switches': {
                'esp': self.esp_switch.get(),
                'esp_mode': self.esp_mode_switch.get(),
                'line': self.line_switch.get(),
                'hp_bar': self.hp_bar_switch.get(),
                'head_hitbox': self.head_hitbox_switch.get(),
                'skeleton': self.skeleton_switch.get(),
                'show_names': self.show_names_switch.get(),
                'show_weapons': self.show_weapons_switch.get(),
                'trigger_bot': self.trigger_switch.get(),
                'trigger_attack_all': self.trigger_attack_all_switch.get(),
                'fov_changer': self.fov_switch.get(),
                'aimbot': self.aimbot_switch.get(),
                'noflash': self.noflash_switch.get(),
            },
            'colors': {
                'enemy': self.enemy_color_entry.get(),
                'ally': self.ally_color_entry.get(),
                'head_hitbox': self.head_hitbox_entry.get(),
                'skeleton': self.skeleton_color_entry.get(),
            }
        }
        
        if save_config(config_name, config_data):
            messagebox.showinfo("Успех", f"Конфиг '{config_name}' сохранен")
            self.refresh_config_list()
        else:
            messagebox.showerror("Ошибка", "Не удалось сохранить конфиг")
    
    def activate_config(self, config_name):
        """Активация выбранного конфига"""
        config_path = os.path.join(CONFIGS_DIR, f"{config_name}.json")
        config_data = load_config(config_path)
        
        if not config_data:
            messagebox.showerror("Ошибка", f"Не удалось загрузить конфиг '{config_name}'")
            return
        
        try:
            # Обновляем переключатели
            if 'switches' in config_data:
                switches = config_data['switches']
                self.esp_switch.select() if switches.get('esp', False) else self.esp_switch.deselect()
                self.esp_mode_switch.select() if switches.get('esp_mode', False) else self.esp_mode_switch.deselect()
                self.line_switch.select() if switches.get('line', False) else self.line_switch.deselect()
                self.hp_bar_switch.select() if switches.get('hp_bar', False) else self.hp_bar_switch.deselect()
                self.head_hitbox_switch.select() if switches.get('head_hitbox', False) else self.head_hitbox_switch.deselect()
                self.skeleton_switch.select() if switches.get('skeleton', False) else self.skeleton_switch.deselect()
                self.show_names_switch.select() if switches.get('show_names', True) else self.show_names_switch.deselect()
                self.show_weapons_switch.select() if switches.get('show_weapons', True) else self.show_weapons_switch.deselect()
                self.trigger_switch.select() if switches.get('trigger_bot', False) else self.trigger_switch.deselect()
                self.trigger_attack_all_switch.select() if switches.get('trigger_attack_all', False) else self.trigger_attack_all_switch.deselect()
                self.fov_switch.select() if switches.get('fov_changer', False) else self.fov_switch.deselect()
                self.aimbot_switch.select() if switches.get('aimbot', False) else self.aimbot_switch.deselect()
                self.noflash_switch.select() if switches.get('noflash', False) else self.noflash_switch.deselect()
            
            # Обновляем цвета
            if 'colors' in config_data:
                self.enemy_color_entry.delete(0, 'end')
                self.enemy_color_entry.insert(0, config_data['colors'].get('enemy', 'FF0000'))
                
                self.ally_color_entry.delete(0, 'end')
                self.ally_color_entry.insert(0, config_data['colors'].get('ally', '00FF00'))
                
                self.head_hitbox_entry.delete(0, 'end')
                self.head_hitbox_entry.insert(0, config_data['colors'].get('head_hitbox', 'FFFF00'))
                
                self.skeleton_color_entry.delete(0, 'end')
                self.skeleton_color_entry.insert(0, config_data['colors'].get('skeleton', 'FF00FF'))
            
            # Обновляем настройки в реальном времени
            self.update_settings()
            
            messagebox.showinfo("Успех", f"Конфиг '{config_name}' активирован")
        except Exception as e:
            messagebox.showerror("Ошибка", f"Ошибка при активации конфига: {str(e)}")
    
    def get_current_settings(self):
        """Получение текущих настроек"""
        return {
            'esp_rendering': self.esp_switch.get(),
            'esp_mode': self.esp_mode_switch.get(),
            'line_rendering': self.line_switch.get(),
            'hp_bar_rendering': self.hp_bar_switch.get(),
            'head_hitbox_rendering': self.head_hitbox_switch.get(),
            'skeleton_rendering': self.skeleton_switch.get(),
            'show_names': self.show_names_switch.get(),
            'show_weapons': self.show_weapons_switch.get(),
            'trigger_bot_enabled': self.trigger_switch.get(),
            'trigger_bot_min_delay': int(self.min_delay_slider.get()),
            'trigger_bot_random_delay': int(self.random_delay_slider.get()),
            'trigger_attack_all': self.trigger_attack_all_switch.get(),
            'fov_changer_enabled': self.fov_switch.get(),
            'fov_value': int(self.fov_slider.get()),
            'aimbot_enabled': self.aimbot_switch.get(),
            'aimbot_target': 0 if self.aimbot_target_combo.get() == "Голова" else 1,
            'aimbot_fov': int(self.aimbot_fov_slider.get()),
            'aimbot_smoothness': int(self.aimbot_smooth_slider.get()),
            'noflash_enabled': self.noflash_switch.get(),
            'noflash_intensity': float(self.noflash_slider.get()),
            'noflash_use_slider': self.noflash_slider_switch.get(),
            'hp_position': self.hp_pos_combo.get().lower(),
            'name_position': self.name_pos_combo.get().lower(),
            'weapon_position': self.weapon_pos_combo.get().lower(),
            'enemy_color': hex_to_rgb(self.enemy_color_entry.get() or "FF0000"),
            'ally_color': hex_to_rgb(self.ally_color_entry.get() or "00FF00"),
            'head_hitbox_color': hex_to_rgb(self.head_hitbox_entry.get() or "FFFF00"),
            'skeleton_color': hex_to_rgb(self.skeleton_color_entry.get() or "FF00FF"),
            'update_settings': True
        }
    
    def update_settings(self, *args):
        """Обновление настроек в реальном времени"""
        new_settings = self.get_current_settings()
        settings_queue.put(new_settings)
    
    def on_closing(self):
        """Обработчик закрытия окна"""
        settings['running'] = False
        
        if stop_trigger_event:
            stop_trigger_event.set()
        if trigger_bot_thread and trigger_bot_thread.is_alive():
            trigger_bot_thread.join(timeout=1.0)
        
        if stop_fov_event:
            stop_fov_event.set()
        if fov_changer_thread and fov_changer_thread.is_alive():
            fov_changer_thread.join(timeout=1.0)
            
        if stop_noflash_event:
            stop_noflash_event.set()
        if noflash_thread and noflash_thread.is_alive():
            noflash_thread.join(timeout=1.0)
        
        self.after(100, self.destroy())
    
    def start_main_script(self):
        global trigger_bot_running, trigger_bot_thread, stop_trigger_event, fov_changer_running, fov_changer_thread, stop_fov_event, noflash_running, noflash_thread, stop_noflash_event
        
        WINDOW_WIDTH = 1920
        WINDOW_HEIGHT = 1080

        print("ПРИВЕТСТВЕМ ВАС В NIGHT FALL (BY MOGD)")
        print("ЧТОБЫ СОФТ РАБОТАЛ В ИГРЕ ПОСТАВЬТЕ ПОЛНОЭКРАНЫЙ В ОКНЕ ИЛИ В ОКНЕ")

        try:
            offsets = requests.get('https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/offsets.json').json()
            client_dll = requests.get('https://raw.githubusercontent.com/a2x/cs2-dumper/main/output/client_dll.json').json()

            dwEntityList = offsets['client.dll']['dwEntityList']
            dwLocalPlayerPawn = offsets['client.dll']['dwLocalPlayerPawn']
            dwViewMatrix = offsets['client.dll']['dwViewMatrix']

            m_iTeamNum = client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_iTeamNum']
            m_lifeState = client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_lifeState']
            m_pGameSceneNode = client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_pGameSceneNode']

            m_modelState = client_dll['client.dll']['classes']['CSkeletonInstance']['fields']['m_modelState']

            m_hPlayerPawn = client_dll['client.dll']['classes']['CCSPlayerController']['fields']['m_hPlayerPawn']

            m_iHealth = client_dll['client.dll']['classes']['C_BaseEntity']['fields']['m_iHealth']

            m_flFlashMaxAlpha = client_dll['client.dll']['classes']['C_CSPlayerPawnBase']['fields']['m_flFlashMaxAlpha']

            m_iszPlayerName = client_dll['client.dll']['classes']['CBasePlayerController']['fields']['m_iszPlayerName']
            
            # Автоматический поиск оффсета оружия (вместо старого m_pClippingWeapon)
            def get_weapon_offset(client_dll):
                try:
                    fields = client_dll['client.dll']['classes']['C_CSPlayerPawnBase']['fields']
                except KeyError:
                    print("[ERROR] В client_dll.json нет класса C_CSPlayerPawnBase")
                    return None, None

                candidates = [
                    "m_pClippingWeapon",
                    "m_hActiveWeapon",
                    "m_hWeapon",
                    "m_hMyWeapons",
                    "m_pWeaponServices"
                ]

                for name in candidates:
                    if name in fields:
                        print(f"[INFO] Найдено поле оружия: {name}")
                        return name, fields[name]

                print("[ERROR] Поле оружия не найдено. Доступные поля:")
                for k in fields.keys():
                    print("   ", k)
                return None, None

            weapon_field, m_weapon_offset = get_weapon_offset(client_dll)
            if not m_weapon_offset:
                print('[CRITICAL] Оффсет оружия не найден — ESP/WeaponName работать не будет')
                m_weapon_offset = 0

            m_AttributeManager = client_dll['client.dll']['classes']['C_EconEntity']['fields']['m_AttributeManager']
            m_Item = client_dll['client.dll']['classes']['C_AttributeContainer']['fields']['m_Item']
            m_iItemDefinitionIndex = client_dll['client.dll']['classes']['C_EconItemView']['fields']['m_iItemDefinitionIndex']

            print("\nОжидание запуска cs2.exe")

            pm = None
            client = None
            
            while settings['running']:
                time.sleep(1)
                try:
                    pm = pymem.Pymem("cs2.exe")
                    client = pymem.process.module_from_name(pm.process_handle, "client.dll").lpBaseOfDll
                    print("CS2.exe найден!")
                    break
                except pymem.exception.ProcessNotFound:
                    if not settings['running']:
                        return
                    print("Ожидание запуска CS2...")
                except Exception as e:
                    print(f"Ошибка: {e}")
                    if not settings['running']:
                        return
                    time.sleep(1)

            time.sleep(1)
            print("Запуск скриптов!")
            os.system("cls" if os.name == 'nt' else 'clear')

            def get_weapon_name_by_index(index):
                weapon_names = {
                    32: "P2000", 61: "USP-S", 4: "Glock", 2: "Dual Berettas",
                    36: "P250", 30: "Tec-9", 63: "CZ75-Auto", 1: "Desert Eagle",
                    3: "Five-SeveN", 64: "R8", 35: "Nova", 25: "XM1014",
                    27: "MAG-7", 29: "Sawed-Off", 14: "M249", 28: "Negev",
                    17: "MAC-10", 23: "MP5-SD", 24: "UMP-45", 19: "P90",
                    26: "Bizon", 34: "MP9", 33: "MP7", 10: "FAMAS",
                    16: "M4A4", 60: "M4A1-S", 8: "AUG", 43: "Galil",
                    7: "AK-47", 39: "SG 553", 40: "SSG 08", 9: "AWP",
                    38: "SCAR-20", 11: "G3SG1", 43: "Flashbang", 44: "Hegrenade",
                    45: "Smoke", 46: "Molotov", 47: "Decoy", 48: "Incgrenage",
                    49: "C4", 31: "Taser", 42: "Knife", 41: "Knife Gold",
                    59: "Knife", 80: "Knife Ghost", 500: "Knife Bayonet",
                    505: "Knife Flip", 506: "Knife Gut", 507: "Knife Karambit",
                    508: "Knife M9", 509: "Knife Tactica", 512: "Knife Falchion",
                    514: "Knife Survival Bowie", 515: "Knife Butterfly",
                    516: "Knife Rush", 519: "Knife Ursus", 520: "Knife Gypsy Jackknife",
                    522: "Knife Stiletto", 523: "Knife Widowmaker"
                }
                return weapon_names.get(index, 'Unknown')

            bone_ids = {
                "head": 6, "neck": 5, "spine": 4, "pelvis": 0,
                "left_shoulder": 13, "left_elbow": 14, "left_wrist": 15,
                "right_shoulder": 9, "right_elbow": 10, "right_wrist": 11,
                "left_hip": 25, "left_knee": 26, "left_ankle": 27,
                "right_hip": 22, "right_knee": 23, "right_ankle": 24,
            }
            
            bone_connections = [
                ("head", "neck"), ("neck", "spine"), ("spine", "pelvis"),
                ("pelvis", "left_hip"), ("left_hip", "left_knee"), ("left_knee", "left_ankle"),
                ("pelvis", "right_hip"), ("right_hip", "right_knee"), ("right_knee", "right_ankle"),
                ("neck", "left_shoulder"), ("left_shoulder", "left_elbow"), ("left_elbow", "left_wrist"),
                ("neck", "right_shoulder"), ("right_shoulder", "right_elbow"), ("right_elbow", "right_wrist"),
            ]

            def update_noflash():
                global noflash_running, noflash_thread, stop_noflash_event
                
                update_settings_from_queue()
                
                if settings['noflash_enabled'] and not noflash_running:
                    print("Запуск Anti-Flash...")
                    stop_noflash_event = threading.Event()
                    noflash = NoFlash(stop_noflash_event, pm, client, {
                        'dwLocalPlayerPawn': dwLocalPlayerPawn,
                        'm_flFlashMaxAlpha': m_flFlashMaxAlpha
                    })
                    noflash_thread = threading.Thread(target=noflash.run, daemon=True)
                    noflash_thread.start()
                elif not settings['noflash_enabled'] and noflash_running:
                    print("Остановка Anti-Flash...")
                    if stop_noflash_event:
                        stop_noflash_event.set()
                    if noflash_thread and noflash_thread.is_alive():
                        noflash_thread.join(timeout=1.0)
                    noflash_running = False

            def update_trigger_bot():
                global trigger_bot_running, trigger_bot_thread, stop_trigger_event
                
                update_settings_from_queue()
                
                if settings['trigger_bot_enabled'] and not trigger_bot_running:
                    print("Запуск Trigger Bot...")
                    stop_trigger_event = threading.Event()
                    trigger_bot = TriggerBot(stop_trigger_event, pm, client)
                    trigger_bot_thread = threading.Thread(target=trigger_bot.run, daemon=True)
                    trigger_bot_thread.start()
                elif not settings['trigger_bot_enabled'] and trigger_bot_running:
                    print("Остановка Trigger Bot...")
                    if stop_trigger_event:
                        stop_trigger_event.set()
                    if trigger_bot_thread and trigger_bot_thread.is_alive():
                        trigger_bot_thread.join(timeout=1.0)
                    trigger_bot_running = False

            def update_fov_changer():
                global fov_changer_running, fov_changer_thread, stop_fov_event
                
                update_settings_from_queue()
                
                if settings['fov_changer_enabled'] and not fov_changer_running:
                    print("Запуск FOV Changer...")
                    stop_fov_event = threading.Event()
                    fov_changer = FOVChanger(stop_fov_event, pm)
                    fov_changer_thread = threading.Thread(target=fov_changer.run, daemon=True)
                    fov_changer_thread.start()
                elif not settings['fov_changer_enabled'] and fov_changer_running:
                    print("Остановка FOV Changer...")
                    if stop_fov_event:
                        stop_fov_event.set()
                    if fov_changer_thread and fov_changer_thread.is_alive():
                        fov_changer_thread.join(timeout=1.0)
                    fov_changer_running = False

            def w2s(mtx, posx, posy, posz, width, height):
                screenW = (mtx[12] * posx) + (mtx[13] * posy) + (mtx[14] * posz) + mtx[15]

                if screenW > 0.001:
                    screenX = (mtx[0] * posx) + (mtx[1] * posy) + (mtx[2] * posz) + mtx[3]
                    screenY = (mtx[4] * posx) + (mtx[5] * posy) + (mtx[6] * posz) + mtx[7]

                    camX = width / 2
                    camY = height / 2

                    x = camX + (camX * screenX / screenW)//1
                    y = camY - (camY * screenY / screenW)//1

                    return [x, y]

                return [-999, -999]

            def aimbot():
                update_settings_from_queue()
                
                if not settings['aimbot_enabled']:
                    return
                    
                try:
                    view_matrix = []
                    for i in range(16):
                        view_matrix.append(pm.read_float(client + dwViewMatrix + i * 4))
                    
                    local_player_pawn_addr = pm.read_longlong(client + dwLocalPlayerPawn)
                    if not local_player_pawn_addr:
                        return
                        
                    local_player_team = pm.read_int(local_player_pawn_addr + m_iTeamNum)
                    
                    best_target = None
                    min_distance = float('inf')
                    center_x = WINDOW_WIDTH / 2
                    center_y = WINDOW_HEIGHT / 2
                    
                    for i in range(1, 64):
                        entity = pm.read_longlong(client + dwEntityList)
                        if not entity:
                            continue

                        list_entry = pm.read_longlong(entity + ((8 * (i & 0x7FFF) >> 9) + 16))
                        if not list_entry:
                            continue

                        entity_controller = pm.read_longlong(list_entry + 120 * (i & 0x1FF))
                        if not entity_controller:
                            continue

                        entity_controller_pawn = pm.read_longlong(entity_controller + m_hPlayerPawn)
                        if not entity_controller_pawn:
                            continue

                        list_entry = pm.read_longlong(entity + (0x8 * ((entity_controller_pawn & 0x7FFF) >> 9) + 16))
                        if not list_entry:
                            continue

                        entity_pawn_addr = pm.read_longlong(list_entry + 120 * (entity_controller_pawn & 0x1FF))
                        if not entity_pawn_addr or entity_pawn_addr == local_player_pawn_addr:
                            continue
                        
                        entity_alive = pm.read_int(entity_pawn_addr + m_lifeState)
                        if entity_alive != 256:
                            continue
                            
                        entity_team = pm.read_int(entity_pawn_addr + m_iTeamNum)
                        if entity_team == local_player_team and not settings['esp_mode']:
                            continue
                        
                        game_scene = pm.read_longlong(entity_pawn_addr + m_pGameSceneNode)
                        bone_matrix = pm.read_longlong(game_scene + m_modelState + 0x80)
                        
                        bone_id = 6 if settings['aimbot_target'] == 0 else 4
                        
                        boneX = pm.read_float(bone_matrix + bone_id * 0x20)
                        boneY = pm.read_float(bone_matrix + bone_id * 0x20 + 0x4)
                        boneZ = pm.read_float(bone_matrix + bone_id * 0x20 + 0x8)
                        
                        bone_pos = w2s(view_matrix, boneX, boneY, boneZ, WINDOW_WIDTH, WINDOW_HEIGHT)
                        if bone_pos[0] == -999 or bone_pos[1] == -999:
                            continue
                        
                        distance = math.sqrt((bone_pos[0] - center_x)**2 + (bone_pos[1] - center_y)**2)
                        
                        if distance < settings['aimbot_fov'] and distance < min_distance:
                            min_distance = distance
                            best_target = bone_pos
                    
                    if best_target:
                        target_x, target_y = best_target
                        
                        diff_x = target_x - center_x
                        diff_y = target_y - center_y
                        
                        smooth = max(1, settings['aimbot_smoothness'])
                        diff_x /= smooth
                        diff_y /= smooth
                        
                        win32api.mouse_event(win32con.MOUSEEVENTF_MOVE, int(diff_x), int(diff_y), 0, 0)
                        
                except Exception as e:
                    pass

            def esp(draw_list):
                update_settings_from_queue()
                
                if not settings['esp_rendering']:
                    return
                
                view_matrix = []
                for i in range(16):
                    try:
                        temp_mat_val = pm.read_float(client + dwViewMatrix + i * 4)
                        view_matrix.append(temp_mat_val)
                    except:
                        view_matrix.append(0.0)

                try:
                    local_player_pawn_addr = pm.read_longlong(client + dwLocalPlayerPawn)
                    if not local_player_pawn_addr:
                        return
                        
                    local_player_team = pm.read_int(local_player_pawn_addr + m_iTeamNum)
                except:
                    return

                center_x = WINDOW_WIDTH / 2
                center_y = WINDOW_HEIGHT * 0.75

                for i in range(64):
                    if not settings['running']:
                        return
                    
                    try:
                        entity = pm.read_longlong(client + dwEntityList)
                        if not entity:
                            continue

                        list_entry = pm.read_longlong(entity + ((8 * (i & 0x7FFF) >> 9) + 16))

                        if not list_entry:
                            continue

                        entity_controller = pm.read_longlong(list_entry + (120) * (i & 0x1FF))

                        if not entity_controller:
                            continue

                        entity_controller_pawn = pm.read_longlong(entity_controller + m_hPlayerPawn)

                        if not entity_controller_pawn:
                            continue

                        list_entry = pm.read_longlong(entity + (0x8 * ((entity_controller_pawn & 0x7FFF) >> 9) + 16))

                        if not list_entry:
                            continue

                        entity_pawn_addr = pm.read_longlong(list_entry + (120) * (entity_controller_pawn & 0x1FF))

                        if not entity_pawn_addr or entity_pawn_addr == local_player_pawn_addr:
                            continue
                        
                        entity_alive = pm.read_int(entity_pawn_addr + m_lifeState)

                        if entity_alive != 256:
                            continue
                        entity_team = pm.read_int(entity_pawn_addr + m_iTeamNum)

                        if entity_team == local_player_team and not settings['esp_mode']:
                            continue
                        
                        if entity_team == local_player_team:
                            color = imgui.get_color_u32_rgba(*settings['ally_color'], 1.0)
                            text_color = imgui.get_color_u32_rgba(0, 1, 0, 1.0)
                        else:
                            color = imgui.get_color_u32_rgba(*settings['enemy_color'], 1.0)
                            text_color = imgui.get_color_u32_rgba(1, 0, 0, 1.0)
                        
                        head_hitbox_color_imgui = imgui.get_color_u32_rgba(*settings['head_hitbox_color'], 1.0)
                        skeleton_color_imgui = imgui.get_color_u32_rgba(*settings['skeleton_color'], 1.0)

                        game_scene = pm.read_longlong(entity_pawn_addr + m_pGameSceneNode)
                        bone_matrix = pm.read_longlong(game_scene + m_modelState + 0x80)

                        try:
                            headX = pm.read_float(bone_matrix + 6 * 0x20)
                            headY = pm.read_float(bone_matrix + 6 * 0x20 + 0x4)
                            headZ = pm.read_float(bone_matrix + 6 * 0x20 + 0x8) + 8

                            head_pos = w2s(view_matrix, headX, headY, headZ, WINDOW_WIDTH, WINDOW_HEIGHT)
                            if head_pos[0] == -999 or head_pos[1] == -999:
                                continue

                            if settings['line_rendering']:
                                legZ = pm.read_float(bone_matrix + 28 * 0x20 + 0x8)
                                leg_pos = w2s(view_matrix, headX, headY, legZ, WINDOW_WIDTH, WINDOW_HEIGHT)
                                if leg_pos[0] == -999 or leg_pos[1] == -999:
                                    continue

                                bottom_left_x = head_pos[0] - (head_pos[0] - leg_pos[0]) // 2
                                bottom_y = leg_pos[1]

                                draw_list.add_line(bottom_left_x, bottom_y, center_x, center_y, color, 2.0)

                            legZ = pm.read_float(bone_matrix + 28 * 0x20 + 0x8)
                            leg_pos = w2s(view_matrix, headX, headY, legZ, WINDOW_WIDTH, WINDOW_HEIGHT)
                            if leg_pos[0] == -999 or leg_pos[1] == -999:
                                continue

                            deltaZ = abs(head_pos[1] - leg_pos[1])
                            leftX = head_pos[0] - deltaZ // 3
                            rightX = head_pos[0] + deltaZ // 3

                            draw_list.add_line(leftX, leg_pos[1], rightX, leg_pos[1], color, 2.0)
                            draw_list.add_line(leftX, leg_pos[1], leftX, head_pos[1], color, 2.0)
                            draw_list.add_line(rightX, leg_pos[1], rightX, head_pos[1], color, 2.0)
                            draw_list.add_line(leftX, head_pos[1], rightX, head_pos[1], color, 2.0)

                            entity_hp = pm.read_int(entity_pawn_addr + m_iHealth)
                            
                            if settings['hp_bar_rendering']:
                                max_hp = 100
                                hp_percentage = min(1.0, max(0.0, entity_hp / max_hp))

                                hp_bar_width = deltaZ // 2
                                hp_bar_height = 5
                                hp_bar_x_left = head_pos[0] - hp_bar_width / 2
                                hp_bar_y_top = head_pos[1] - deltaZ / 6
                                hp_bar_y_bottom = hp_bar_y_top - hp_bar_height

                                draw_list.add_rect_filled(hp_bar_x_left, hp_bar_y_bottom, hp_bar_x_left + hp_bar_width, hp_bar_y_top, imgui.get_color_u32_rgba(0,0, 0, 0.7))
                                draw_list.add_rect_filled(hp_bar_x_left, hp_bar_y_bottom, hp_bar_x_left + (hp_bar_width * hp_percentage), hp_bar_y_top, color)
                            else:
                                text = f"{entity_hp} HP"
                                
                                if settings['hp_position'] == 'top':
                                    text_x = head_pos[0] - 20
                                    text_y = head_pos[1] - 20
                                elif settings['hp_position'] == 'bottom':
                                    text_x = head_pos[0] - 20
                                    text_y = leg_pos[1] + 5
                                elif settings['hp_position'] == 'left':
                                    text_x = leftX - 30
                                    text_y = head_pos[1] - 10
                                elif settings['hp_position'] == 'right':
                                    text_x = rightX + 5
                                    text_y = head_pos[1] - 10
                                
                                shadow_color = imgui.get_color_u32_rgba(0, 0, 0, 1.0)
                                draw_list.add_text(text_x + 1, text_y + 1, shadow_color, text)
                                draw_list.add_text(text_x, text_y, text_color, text)

                            if settings['head_hitbox_rendering']:
                                head_hitbox_size = (rightX - leftX) / 5
                                head_hitbox_radius = head_hitbox_size * 2 ** 0.5 / 2
                                head_hitbox_x = leftX + 2.5 * head_hitbox_size
                                head_hitbox_y = head_pos[1] + deltaZ / 8
                                
                                draw_list.add_circle_filled(head_hitbox_x, head_hitbox_y, head_hitbox_radius, head_hitbox_color_imgui)

                            if settings['skeleton_rendering']:
                                bone_positions = {}
                                
                                for bone_name, bone_id in bone_ids.items():
                                    try:
                                        boneX = pm.read_float(bone_matrix + bone_id * 0x20)
                                        boneY = pm.read_float(bone_matrix + bone_id * 0x20 + 0x4)
                                        boneZ = pm.read_float(bone_matrix + bone_id * 0x20 + 0x8)
                                        
                                        bone_pos = w2s(view_matrix, boneX, boneY, boneZ, WINDOW_WIDTH, WINDOW_HEIGHT)
                                        if bone_pos[0] != -999 and bone_pos[1] != -999:
                                            bone_positions[bone_name] = bone_pos
                                    except:
                                        continue
                                
                                for connection in bone_connections:
                                    if connection[0] in bone_positions and connection[1] in bone_positions:
                                        draw_list.add_line(
                                            bone_positions[connection[0]][0], bone_positions[connection[0]][1],
                                            bone_positions[connection[1]][0], bone_positions[connection[1]][1],
                                            skeleton_color_imgui, 1.0
                                        )

                            if settings['show_names']:
                                try:
                                    player_name = pm.read_string(entity_controller + m_iszPlayerName, 32)
                                    if player_name:
                                        if settings['name_position'] == 'top':
                                            name_x = head_pos[0] - len(player_name) * 3
                                            name_y = head_pos[1] - 30
                                        else:  # bottom
                                            name_x = head_pos[0] - len(player_name) * 3
                                            name_y = leg_pos[1] + 25
                                        
                                        shadow_color = imgui.get_color_u32_rgba(0, 0, 0, 1.0)
                                        draw_list.add_text(name_x + 1, name_y + 1, shadow_color, player_name)
                                        draw_list.add_text(name_x, name_y, text_color, player_name)
                                except:
                                    pass

                            if settings['show_weapons']:
                                try:
                                    weapon_pointer = pm.read_longlong(entity_pawn_addr + m_weapon_offset)
                                    if weapon_pointer:
                                        weapon_index = pm.read_int(weapon_pointer + m_AttributeManager + m_Item + m_iItemDefinitionIndex)
                                        weapon_name = get_weapon_name_by_index(weapon_index)
                                        
                                        if settings['weapon_position'] == 'top':
                                            weapon_x = head_pos[0] - len(weapon_name) * 3
                                            weapon_y = head_pos[1] - 45
                                        elif settings['weapon_position'] == 'bottom':
                                            weapon_x = head_pos[0] - len(weapon_name) * 3
                                            weapon_y = leg_pos[1] + 10
                                        elif settings['weapon_position'] == 'left':
                                            weapon_x = leftX - 30
                                            weapon_y = head_pos[1] + 10
                                        elif settings['weapon_position'] == 'right':
                                            weapon_x = rightX + 5
                                            weapon_y = head_pos[1] + 10
                                        
                                        shadow_color = imgui.get_color_u32_rgba(0, 0, 0, 1.0)
                                        draw_list.add_text(weapon_x + 1, weapon_y + 1, shadow_color, weapon_name)
                                        draw_list.add_text(weapon_x, weapon_y, text_color, weapon_name)
                                except:
                                    pass

                        except Exception as e:
                            continue
                    except:
                        continue

            def main():
                if not glfw.init():
                    print("Не удалось инициализировать OpenGL контекст")
                    exit(1)
                    
                glfw.window_hint(glfw.TRANSPARENT_FRAMEBUFFER, glfw.TRUE)
                window = glfw.create_window(WINDOW_WIDTH, WINDOW_HEIGHT, "ESP VIEW", None, None)

                hwnd = glfw.get_win32_window(window)

                style = win32gui.GetWindowLong(hwnd, win32con.GWL_STYLE)
                style &= ~(win32con.WS_CAPTION | win32con.WS_THICKFRAME)
                win32gui.SetWindowLong(hwnd, win32con.GWL_STYLE, style)

                ex_style = win32con.WS_EX_TRANSPARENT | win32con.WS_EX_LAYERED
                win32gui.SetWindowLong(hwnd, win32con.GWL_EXSTYLE, ex_style)

                win32gui.SetWindowPos(hwnd, win32con.HWND_TOPMOST, -2, -2, 0, 0,
                                      win32con.SWP_NOSIZE | win32con.SWP_NOACTIVATE)

                glfw.make_context_current(window)

                imgui.create_context()
                impl = GlfwRenderer(window)

                last_trigger_check = time.time()
                last_fov_check = time.time()
                last_noflash_check = time.time()
                
                while not glfw.window_should_close(window) and settings['running']:
                    if time.time() - last_trigger_check > 0.5:
                        update_trigger_bot()
                        last_trigger_check = time.time()
                    
                    if time.time() - last_fov_check > 0.5:
                        update_fov_changer()
                        last_fov_check = time.time()
                    
                    if time.time() - last_noflash_check > 0.5:
                        update_noflash()
                        last_noflash_check = time.time()
                    
                    aimbot()
                    
                    glfw.poll_events()
                    impl.process_inputs()

                    imgui.new_frame()

                    imgui.set_next_window_size(WINDOW_WIDTH, WINDOW_HEIGHT)
                    imgui.set_next_window_position(0,0)

                    imgui.begin("overlay", flags = imgui.WINDOW_NO_TITLE_BAR | imgui.WINDOW_NO_RESIZE | 
                                imgui.WINDOW_NO_SCROLLBAR | imgui.WINDOW_NO_COLLAPSE | imgui.WINDOW_NO_BACKGROUND)
                    draw_list = imgui.get_window_draw_list()

                    esp(draw_list)

                    imgui.end()
                    imgui.end_frame()

                    gl.glClearColor(0, 0, 0, 0)
                    gl.glClear(gl.GL_COLOR_BUFFER_BIT)
                    imgui.render()
                    impl.render(imgui.get_draw_data())

                    glfw.swap_buffers(window)

                impl.shutdown()
                glfw.terminate()
                settings['running'] = False

            main()
            
        except Exception as e:
            print(f"Критическая ошибка: {e}")
            import traceback
            traceback.print_exc()
        finally:
            settings['running'] = False
            if stop_trigger_event:
                stop_trigger_event.set()
            if trigger_bot_thread and trigger_bot_thread.is_alive():
                trigger_bot_thread.join(timeout=1.0)
            if stop_fov_event:
                stop_fov_event.set()
            if fov_changer_thread and fov_changer_thread.is_alive():
                fov_changer_thread.join(timeout=1.0)
            if stop_noflash_event:
                stop_noflash_event.set()
            if noflash_thread and noflash_thread.is_alive():
                noflash_thread.join(timeout=1.0)

if __name__ == '__main__':
    app = App()
    app.protocol("WM_DELETE_WINDOW", app.on_closing)
    app.mainloop()
