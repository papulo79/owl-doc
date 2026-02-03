# 🦉 Documentación OWL (Odoo Web Library)

Documentación completa en español para aprender y trabajar con OWL, el framework de frontend oficial de Odoo.

## 📚 Contenido

Esta documentación cubre desde los conceptos fundamentales hasta ejemplos avanzados de integración con Odoo:

### Conceptos
- **[Conceptos Fundamentales](owl_basics.html)**: Arquitectura, componentes, ciclo de vida
- **[Hooks de OWL](owl_hooks.html)**: Todos los hooks principales con ejemplos
- **[Patrones Comunes](owl_patterns.html)**: Patrones reutilizables para comunicación de componentes

### Ejemplos
- **[Ejemplos de Código](owl_examples.html)**: Componentes funcionales listos para copiar
- **[Ejercicios Prácticos - Cap. 1](owl_exercises.html)**: 14 ejercicios del Capítulo 1 (OWL Components)
- **[Ejercicios Avanzados - Cap. 2 & 3](owl_exercises_advanced.html)**: Reactivity, Input Binding e integración con servicios

### Integración con Odoo
- **[Vistas Web Personalizadas](owl_web_views.html)**: Widgets web, forms para website
- **[Vistas Backend Personalizadas](owl_backend_views.html)**: Custom views, field widgets
- **[Estructura de Proyecto](owl_project_structure.html)**: Cómo organizar un módulo OWL

### Recursos
- **[Guía de Aprendizaje](owl_learning_guide.html)**: Ruta estructurada paso a paso
- **[Recursos y Referencias](resources.html)**: Documentación oficial, herramientas, comunidad

## 🎯 Ruta de Aprendizaje Sugerida

### Nivel 1 - Fundamentos (2-3 semanas)
1. [Conceptos Fundamentales](owl_basics.html)
2. [Hooks de OWL](owl_hooks.html)
3. [Ejercicios Prácticos - Cap. 1](owl_exercises.html) (14 ejercicios)

### Nivel 2 - Intermedio (2-3 semanas)
4. [Ejercicios Avanzados - Cap. 2](owl_exercises_advanced.html)
5. [Patrones Comunes](owl_patterns.html)
6. [Vistas Web Personalizadas](owl_web_views.html)

### Nivel 3 - Avanzado (3-4 semanas)
7. [Ejercicios Avanzados - Cap. 3](owl_exercises_advanced.html)
8. [Vistas Backend Personalizadas](owl_backend_views.html)
9. [Estructura de Proyecto](owl_project_structure.html)

## 🚀 Cómo Empezar

1. **Requisitos previos:**
   - Odoo versión 16+ instalado
   - Navegador con modo debug activo (`?debug=assets`)
   - Editor de código (VS Code recomendado)
   - Owl Devtools instalado en el navegador

2. **Primeros pasos:**
   ```bash
   # 1. Clona o copia esta documentación
   # 2. Abre owl_basics.html en tu navegador
   # 3. Sigue la guía de aprendizaje en owl_learning_guide.html
   # 4. Practica con los ejercicios en owl_exercises.html
   ```

3. **Modo Debug:**
   ```
   Para ver código no minificado y debuggear mejor:
   https://tu-odoo.com/?debug=assets
   ```

## 📖 Estructura de la Documentación

```
owl_documentation/
├── owl_index.html              # Índice principal
├── owl_basics.html              # Conceptos fundamentales
├── owl_hooks.html               # Hooks de OWL
├── owl_patterns.html             # Patrones comunes
├── owl_web_views.html           # Vistas web (frontend)
├── owl_backend_views.html       # Vistas backend (admin)
├── owl_examples.html            # Ejemplos de código
├── owl_exercises.html           # Ejercicios Cap. 1
├── owl_exercises_advanced.html  # Ejercicios Cap. 2 & 3
├── owl_project_structure.html   # Estructura de proyecto
├── owl_learning_guide.html      # Guía de aprendizaje
├── resources.html               # Recursos y referencias
└── AGENTS.md                   # Guía para agentes de desarrollo
```

## 📊 Estadísticas

- **Ejercicios completos:** 17/17 (100%)
- **Capítulos cubiertos:** 3/5 (60%)
- **Total de HTML:** 12 archivos
- **Líneas de documentación:** ~3,000+

## 🛠️ Herramientas Recomendadas

### Extensiones del Navegador
- **Owl Devtools**: Para inspeccionar componentes OWL
- **React DevTools**: Para entender conceptos similares (hooks)

### VS Code Extensions
- **ESLint**: Para validación de código
- **Prettier**: Para formatear código
- **Auto Rename Tag**: Para renombrar etiquetas XML

## 📝 Ejercicios Disponibles

### Capítulo 1: OWL Components (14 ejercicios)
1. Mostrar un contador
2. Extraer contador en subcomponente
3. Card simple
4. Mostrar HTML seguro (t-esc vs t-out)
5. Validación de props
6. Suma de dos contadores
7. Todo List básica
8. Atributos dinámicos
9. Agregar tarea con focus en input
10. Toggle de tareas
11. Eliminar tareas
12. Generic Card con slots
13. Renderizado condicional
14. Proyecto final: Todo List completa

### Capítulo 2: Reactivity & Input Binding (1 ejercicio)
1. Two-way binding con formularios

### Capítulo 3: Service Integration (2 ejercicios)
1. Integrar con servicio ORM
2. Widget de dashboard con servicios

## 🔗 Recursos Oficiales

- [OWL GitHub Repository](https://github.com/odoo/owl)
- [Odoo Documentation](https://www.odoo.com/documentation/18.0/developer/tutorials/discover_js_framework/)
- [OWL Playground](https://odoo.github.io/owl/playground/)
- [Odoo Forum](https://www.odoo.com/forum/)

## 🤝 Contribuir

Esta documentación está basada en el tutorial oficial de Odoo y puede mejorarse continuamente. Si encuentras errores o quieres agregar contenido:

1. Lee [AGENTS.md](AGENTS.md) para entender las convenciones de código
2. Mantén el formato HTML consistente
3. Usa español para todo el texto
4. Asegúrate de que los ejemplos de código sean correctos

## 📄 Licencia

Esta documentación es para fines educativos. OWL y Odoo son marcas registradas de Odoo S.A.

## 🎓 Agradecimientos

- Equipo de Odoo por crear OWL
- Comunidad de Odoo por contribuir con ejemplos y mejoras
- Documentación oficial de Odoo como fuente principal

---

**Última actualización:** Enero 2026  
**Versión de OWL documentada:** 2.x (Odoo 16+)  
**Autoría:** Documentación generada para aprendizaje
