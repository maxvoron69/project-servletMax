# project-servletMax

«Крестики-нолики» на сервлетах — учебный проект JavaRush по Java Web.

## Возможности

- игровое поле и знаки (`Field`, `Sign`), проверка победителя
- ход игрока и логика партии (`LogicServlet`)
- инициализация (`InitServlet`) и рестарт партии (`RestartServlet`)
- интерфейс на JSP + jQuery (`index.jsp`, `static/`)

## Стек

- Java, Maven (war)
- Servlet API, JSP/JSTL, jQuery

## Запуск

```bash
mvn package
```

War из `target/` развернуть в Tomcat (или запустить из IntelliJ IDEA с настроенным Tomcat).
