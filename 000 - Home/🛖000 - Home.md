# 🚀 Dashboard Central

> *"Un solo lugar para gobernar todo mi flujo de trabajo."*

---

### 📌 Accesos Rápidos
- [[🔐Ciberseguridad]]
- [[｡🇯‌🇸‌ JavaScript]]
- [[𖦥 Git y control de versiones]]

---

### 📥 Tareas Pendientes (Automatizado)
```dataview
TASK
WHERE !completed
SORT due ASC
LIMIT 10
```

---

### 📝 Notas Recientes por Mapear
```dataview
LIST
FROM ""
WHERE contains(file.tags, "inbox") OR status = "por-mapear"
SORT file.mtime DESC
LIMIT 5
```