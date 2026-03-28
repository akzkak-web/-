⚠️ LEGAL DISCLAIMER  
This project is for **non-medical environmental comfort only**.  
SGP30 provides estimated eCO₂ values (not medical-grade).  
DO NOT use for health diagnosis, infection control, or life-support.  
User assumes all risks. Consult professionals for medical needs.  
Project inspired by open-source spirit to improve daily living quality.

# -
用负压的形式换空气

# BedBreeze
> ⚠️ **重要声明**：本项目为环境改善类开源硬件原型，不可用于疾病治疗、预防或替代专业医疗设备。使用前请咨询环境/安全专业人士，确保符合当地法规。

## 🌱 项目目标
通过低负压抽风+自然补气原理，改善卧床区域空气环境

## 🔧 核心设计
- **安全负压**：可选微型静音风扇（<30dB）+ 可调风速，负压值严格控制在安全范围（避免影响呼吸）
- **模块化**：esp8266 主控 + 可选传感器（DHT22温湿度、粉尘传感器）
- **物理隔离**：抽气口置于床底/侧边导流槽
- **开启条件**：二氧化碳浓度到达一定量 

## 📦 硬件清单（示例）
- 主控：esp 8266
- 风扇：12V 低噪轴流风扇
- 传感器：DHT22（可选）
- 电源：隔离式12V适配器

直接复制进Arduino IDE就可以了

使用说明
上电：先接5V（NodeMCU），再接12V（风扇电路）
连WiFi：手机搜索WiFi → 连接 BedBreeze_Setup（无密码）
打开配置页：浏览器访问 192.168.4.1
设置参数：
调整"触发阈值"（建议800~1200ppm）
点"💾 保存"（自动存入EEPROM）

