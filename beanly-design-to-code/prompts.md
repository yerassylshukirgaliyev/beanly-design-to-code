# Prompts

> Важно: код в этом репозитории я (Claude) получил через коннектор Figma MCP в чате Claude, а не через VS Code + Copilot.
> Для защиты запустите промпты P1/P2 в VS Code и сохраните свои результаты рядом (`v1-vscode/`, `v2-vscode/`).

## Что реально вызывалось (Figma MCP, remote server https://mcp.figma.com/mcp)
1. `whoami` - проверка авторизации
2. `create_new_file` - создан файл `Beanly - Design-to-Code (v1)` (luVk0h2jBUUeF6N2pBz4rv)
3. `use_figma` - переменные, текстовые стили, компоненты, две версии лендинга
4. `get_design_context` для узла `3:5` (v1) и `3:85` (v2), clientLanguages=html,css

## P1 - первая генерация (для VS Code, ссылка на v1)
```
Implement this Figma frame as a responsive landing page using HTML + CSS (no frameworks):
https://www.figma.com/design/luVk0h2jBUUeF6N2pBz4rv/?node-id=3-5
Use get_design_context and get_variable_defs. Map Figma variables to CSS custom properties in :root.
Reuse one CSS class per Figma component variant. Keep layer names as class names where sensible.
Add a breakpoint at 768px. Output index.html and styles.css.
```

## P2 - после правок дизайна (для VS Code, ссылка на v2)
```
Figma file was updated: layers renamed, colors and spacing bound to variables, Auto Layout everywhere.
Regenerate from scratch from https://www.figma.com/design/luVk0h2jBUUeF6N2pBz4rv/?node-id=3-85
Same constraints as before: tokens in :root, class per component variant, 768px breakpoint.
```

## P3 - бонус (код -> Figma)
```
Send the running page at http://localhost:5500/v2/index.html to Figma as editable layers in
https://www.figma.com/design/luVk0h2jBUUeF6N2pBz4rv/
```
(Не выполнялось: нужен запуск страницы локально и инструмент generate_figma_design в вашем клиенте.)
