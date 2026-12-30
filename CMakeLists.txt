# For more information about build system see
# https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/build-system.html
# The following five lines of boilerplate have to be in your project's
# CMakeLists in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.16)

# Thêm 2 dòng này để tương thích ngược hằng số màu màn hình của IDF v5.x trên IDF v6.1:
add_compile_definitions(LCD_RGB_ENDIAN_RGB=LCD_RGB_ELEMENT_ORDER_RGB)
add_compile_definitions(LCD_RGB_ENDIAN_BGR=LCD_RGB_ELEMENT_ORDER_BGR)
add_compile_definitions(rgb_endian=rgb_ele_order)
add_compile_definitions(color_space=rgb_ele_order)
add_compile_definitions(ESP_LCD_COLOR_SPACE_RGB=LCD_RGB_ELEMENT_ORDER_RGB)
add_compile_definitions(ESP_LCD_COLOR_SPACE_BGR=LCD_RGB_ELEMENT_ORDER_BGR)
add_compile_options(-Wno-error)

add_compile_definitions(i2s_port_t=int)
add_compile_definitions(esp_lcd_new_panel_io_i2c_v2=esp_lcd_new_panel_io_i2c)






set(PROJECT_VER "2.0.5.06")

# set(CMAKE_CXX_STANDARD 17)

# Add this line to disable the specific warning
add_compile_options(-Wno-missing-field-initializers)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(xiaozhi_vn)
