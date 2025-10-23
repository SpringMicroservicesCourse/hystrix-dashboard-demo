# Hystrix Dashboard Demo ⚡

[![Java](https://img.shields.io/badge/Java-11-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.1.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Greenwich.SR1-blue.svg)](https://spring.io/projects/spring-cloud)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

Hystrix Dashboard Demo 是一個基於 Spring Cloud Netflix Hystrix Dashboard 的監控儀表板專案，主要用於即時監控微服務架構中的熔斷器狀態和服務健康狀況。

### 核心功能
- **即時監控**：提供圖形化介面監控 Hystrix 熔斷器的運行狀態
- **流量統計**：顯示服務調用的成功/失敗次數、響應時間等關鍵指標
- **熔斷狀態**：即時展示熔斷器的開啟、關閉、半開狀態
- **錯誤率監控**：監控服務調用的錯誤率和異常情況

### 解決問題
- 微服務架構中服務健康狀況的可視化監控
- 熔斷器狀態的即時觀察和警報
- 服務調用性能指標的集中展示
- 系統故障的快速定位和診斷

### 目標使用者
- 微服務架構的開發團隊
- 系統運維人員
- 需要監控服務健康狀況的技術人員

> 💡 **為什麼選擇 Hystrix Dashboard？**
> - **即時可視化**：提供直觀的圖形化監控介面
> - **輕量級部署**：獨立的 Web 應用，部署簡單
> - **豐富指標**：涵蓋流量、錯誤率、響應時間等關鍵指標
> - **整合便利**：與 Spring Cloud 生態系統完美整合

### 🎯 專案特色

- **即時監控**：支援即時刷新，動態展示服務狀態
- **多端點支援**：可同時監控多個 Hystrix Stream 端點
- **圖形化展示**：提供直觀的圓環圖和統計圖表
- **配置簡單**：只需添加依賴和註解即可啟用

## 技術棧

### 核心框架
- **Spring Boot 2.1.4** - 快速開發微服務應用的框架
- **Spring Cloud Greenwich.SR1** - 微服務架構的雲端原生框架
- **Netflix Hystrix Dashboard** - 熔斷器監控儀表板

### 開發工具與輔助
- **Maven** - 專案建置和依賴管理工具
- **Java 11** - 程式語言運行環境

## 專案結構

```
hystrix-dashboard-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/cloud/hystrix/
│   │   │       └── HystrixDashboardDemoApplication.java  # 主程式入口
│   │   └── resources/
│   │       └── application.properties                    # 應用程式配置
│   └── test/
├── pom.xml                                              # Maven 配置
├── README.md                                            # 專案說明文件
└── LICENSE                                              # 授權文件
```

## 快速開始

### 前置需求
- **Java 11** 或更高版本
- **Maven 3.6** 或更高版本
- **相關微服務**：需要監控的 Hystrix Stream 端點

### 安裝與執行

1. **克隆此倉庫：**
```bash
git clone <repository-url>
cd hystrix-dashboard-demo
```

2. **編譯專案：**
```bash
mvn clean compile
```

3. **執行應用程式：**
```bash
mvn spring-boot:run
```

4. **訪問儀表板：**
```
http://localhost:9090/hystrix
```

### 配置 Hystrix Stream 端點

在儀表板頁面中，輸入要監控的 Hystrix Stream 端點 URL，例如：
```
http://localhost:8080/actuator/hystrix.stream
```

## 進階說明

### 環境變數
```properties
# 服務端口配置
server.port=9090

# 可選：自定義 Hystrix Dashboard 路徑
management.endpoints.web.base-path=/actuator
```

### 設定檔說明
```properties
# application.properties 主要設定
server.port=9090  # 設定服務運行端口為 9090
```

### 主程式註解說明

```java
package tw.fengqing.spring.cloud.hystrix;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.hystrix.dashboard.EnableHystrixDashboard;

/**
 * Hystrix Dashboard 主程式入口
 * 
 * @EnableHystrixDashboard 註解說明：
 * - 啟用 Hystrix Dashboard 功能
 * - 自動配置 Hystrix Dashboard 相關的 Bean
 * - 提供 Web 介面用於監控 Hystrix 熔斷器狀態
 */
@SpringBootApplication
@EnableHystrixDashboard
public class HystrixDashboardDemoApplication {

    /**
     * 應用程式主入口方法
     * 
     * @param args 命令列參數
     */
    public static void main(String[] args) {
        SpringApplication.run(HystrixDashboardDemoApplication.class, args);
    }
}
```

## 相關專案

本專案與以下相關專案配合使用：

- **hystrix-stream-customer-service**：提供 Hystrix Stream 端點的客戶服務
- **turbine-demo**：聚合多個 Hystrix Stream 的 Turbine 服務
- **hystrix-customer-service**：使用 Hystrix 熔斷器的客戶服務

## 參考資源

- [Spring Cloud Netflix Hystrix Dashboard 官方文件](https://spring.io/projects/spring-cloud-netflix)
- [Netflix Hystrix 官方文件](https://github.com/Netflix/Hystrix)
- [Spring Boot Actuator 監控端點](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)

## 注意事項與最佳實踐

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 安全性 | 生產環境訪問控制 | 配置適當的認證和授權機制 |
| 網路 | Stream 端點訪問 | 確保網路連通性和防火牆設定 |
| 效能 | 監控頻率 | 根據需求調整刷新頻率，避免過度消耗資源 |

### 🔒 最佳實踐指南

- **生產環境部署**：建議在生產環境中配置適當的安全措施，如 HTTPS、認證等
- **網路配置**：確保 Dashboard 能夠訪問到目標服務的 Hystrix Stream 端點
- **監控整合**：考慮將 Hystrix 指標整合到統一的監控系統中（如 Prometheus + Grafana）
- **備份方案**：建議使用 Turbine 聚合多個服務的 Hystrix Stream，提供統一的監控入口

### 常見問題排解

1. **無法訪問 Dashboard**
   - 檢查服務是否正常啟動
   - 確認端口 9090 未被佔用
   - 檢查防火牆設定

2. **無法連接到 Hystrix Stream**
   - 確認目標服務已啟用 Hystrix Stream 端點
   - 檢查網路連通性
   - 確認 URL 格式正確

3. **監控數據不更新**
   - 檢查目標服務是否有流量
   - 確認 Hystrix 熔斷器已正確配置
   - 檢查 Stream 端點是否正常響應

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2024年12月**  
**👨‍💻 維護者：風清雲談團隊**
