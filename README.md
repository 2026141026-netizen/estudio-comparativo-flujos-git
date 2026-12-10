# Estudio comparativo de flujos de trabajo con Git en proyectos de ingeniería

Repositorio académico del curso **Herramientas Tecnológicas para Ingeniería** de la Escuela Profesional de Ingeniería de Sistemas, Universidad Nacional de Huancavelica.

## Integrantes

1. **Quispe Oscco Jefferis**
2. **Sedano Taipe Jonatan**
3. **Taipe de la Cruz Danny**

## Objetivo

Comparar Git Flow, GitHub Flow y Trunk-Based Development; explicar los conceptos básicos de CI/CD con GitHub Actions; revisar un caso de colaboración open source; e identificar riesgos y medidas de prevención al manejar credenciales.

## Contenido del repositorio

```text
estudio-comparativo-flujos-git/
├── .github/
│   └── workflows/
│       └── pruebas-python.yml
├── docs/
│   └── comparacion-flujos.md
├── src/
│   └── calculadora.py
├── tests/
│   └── test_calculadora.py
├── .gitignore
└── README.md
```

## Ejemplo funcional

El proyecto incluye una calculadora sencilla en Python y pruebas automatizadas con `unittest`.

Para ejecutar el programa:

```bash
python src/calculadora.py
```

Para ejecutar las pruebas:

```bash
python -m unittest discover -s tests -v
```

## Automatización CI/CD

El workflow ubicado en `.github/workflows/pruebas-python.yml` se ejecuta cuando se hace `push` a la rama `principal` o se abre/actualiza un Pull Request dirigido a esa rama. Instala Python y ejecuta las pruebas automáticamente.

> Este ejemplo demuestra Integración Continua (CI). No realiza despliegue automático a un servidor.

## Cómo contribuir al ejemplo

1. Crear una rama para el cambio: `git switch -c feature/nueva-mejora`.
2. Modificar el código o agregar una prueba.
3. Ejecutar las pruebas localmente.
4. Guardar los cambios con `git add .` y `git commit -m "Agrega nueva mejora"`.
5. Subir la rama y abrir un Pull Request hacia `principal`.
6. Revisar que el workflow termine correctamente antes de integrar.

## Seguridad

No guardar contraseñas, tokens, claves API ni archivos `.env` en el repositorio. Utilizar variables de entorno o GitHub Secrets cuando un proceso automatizado necesite credenciales. Si una credencial se publica por error, revocarla o rotarla inmediatamente.

## Referencias útiles

- Git: https://git-scm.com/docs
- GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow
- GitHub Actions: https://docs.github.com/en/actions
- Kubernetes - guía para contribuir: https://www.kubernetes.dev/docs/guide/contributing/
- GitHub - Push protection: https://docs.github.com/en/code-security/concepts/secret-security/push-protection

---
**Universidad Nacional de Huancavelica — 2026**
