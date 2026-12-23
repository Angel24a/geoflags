# GeoFlags — guía para Claude

App para aprender banderas, capitales, formas y ubicación de países. Expo (React Native) + TypeScript. Detalles en `README.md`.
Lee también `AGENTS.md` antes de tocar código de Expo.

**Este repo es público**: no subas nada personal ni claves privadas.

## Ejecutar

```bash
npm install
npx expo start      # QR para el móvil, o «w» para el navegador
npm run typecheck
npm test
npm run build:data  # regenera src/data/generated/
```

## Publicar

Cada push a `main` o a una rama `claude/…` compila el APK con GitHub Actions y actualiza la release `apk-latest`, que las apps
instaladas detectan como versión nueva. Si solo cambias documentación, añade `[skip ci]` al mensaje del commit.

## Normas para trabajar aquí

- Este repo contiene **un solo proyecto**. No metas otros proyectos dentro: cada uno va en `Proyectos\<nombre>` con su propio repo.
- Al empezar, `git pull`. Al terminar, commit con un mensaje claro y `git push`. No hay subida automática.
- No uses `git push --force` ni subas `.env`, claves o datos personales.
- El usuario no domina Git: explica cada paso en una o dos líneas.
