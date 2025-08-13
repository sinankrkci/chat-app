

 Teknolojiler

- **Backend**: Spring Boot 3.5.4, Java 21
- **Frontend**: HTML5, CSS3, JavaScript (ES5+)
- **WebSocket**: STOMP, SockJS
- **Build Tool**: Maven
- **UI Framework**: Bootstrap 5.3.7
- **Lombok**: Java boilerplate kod azaltma

 Gereksinimler
- Java 21 veya üzeri
- Maven 3.6+

 Proje Yapısı

```
src/
├── main/
│   ├── java/com/chat/app/
│   │   ├── AppApplication.java          # Ana uygulama
│   │   ├── controller/
│   │   │   └── ChatController.java     # Chat controller
│   │   ├── config/
│   │   │   └── WebSocketConfig.java    # WebSocket konfigürasyonu
│   │   └── model/
│   │       └── ChatMessage.java        # Mesaj modeli
│   └── resources/
│       ├── templates/
│       │   └── chat.html              # Ana sayfa
│       └── application.properties      # Uygulama ayarları
```

