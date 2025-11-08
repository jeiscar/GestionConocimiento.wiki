# ⚙️ Metodología

Este proyecto implementa un **modelo de desarrollo colaborativo y controlado**, basado en las mejores prácticas de **GitFlow**, **QA automatizado**, **versionado semántico (SemVer)** y **gobernanza de PRs mediante OPA (Open Policy Agent)**.

Su objetivo principal es garantizar **transparencia, calidad y trazabilidad** en la evolución del código.

---

## 🌿 Estructura de Ramas

| Rama | Color | Propósito |
|------|--------|------------|
| `main` | 🟩 Verde | Versión estable / Producción |
| `develop` | 🟧 Naranja | Integración de funcionalidades |
| `qa` | 🟨 Amarillo | Validación funcional / Aceptación |
| `feature/*` | 🟦 Azul | Una por cada nueva funcionalidad |
| `hotfix/*` | 🟪 Morado | Corrección crítica en producción |

---

## 🔄 Flujo GitFlow + QA

```bash
# Flujo general de ramas
feature/*  --->  develop  --->  qa  --->  main (tag vX.Y.Z)
                  ^          |
                  |          v
              hotfix/*  <----
<html>
<body>
<!--StartFragment--><p data-start="1306" data-end="1328"><strong data-start="1306" data-end="1328">Pasos principales:</strong></p>
<ol data-start="1329" data-end="1598">
<li data-start="1329" data-end="1409">
<p data-start="1332" data-end="1409"><code data-start="1332" data-end="1351">Feature → Develop</code>: integración de nuevas funcionalidades (<code data-start="1392" data-end="1407">merge --no-ff</code>).</p>
</li>
<li data-start="1410" data-end="1458">
<p data-start="1413" data-end="1458"><code data-start="1413" data-end="1427">Develop → QA</code>: pruebas de integración y E2E.</p>
</li>
<li data-start="1459" data-end="1524">
<p data-start="1462" data-end="1524"><code data-start="1462" data-end="1473">QA → Main</code>: release con etiquetado de versión (<code data-start="1510" data-end="1522">tag vX.Y.Z</code>).</p>
</li>
<li data-start="1525" data-end="1598">
<p data-start="1528" data-end="1598"><code data-start="1528" data-end="1536">Hotfix</code> desde <code data-start="1543" data-end="1549">main</code>: corrección urgente, merge a <code data-start="1579" data-end="1585">main</code> y <code data-start="1588" data-end="1597">develop</code>.</p>
</li>
</ol>
<hr data-start="1600" data-end="1603">
<h2 data-start="1605" data-end="1634">✍️ Convenciones de Commits</h2>
<p data-start="1636" data-end="1720">Se utiliza el formato <strong data-start="1658" data-end="1672">imperativo</strong> siguiendo las reglas de <em data-start="1697" data-end="1719">Conventional Commits</em>:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción
-- | --
feat: | Nueva funcionalidad
fix: | Corrección de error
docs: | Cambios en documentación
refactor: | Mejora del código sin cambiar funcionalidad
perf: | Optimización de rendimiento
build: | Cambios en la configuración de compilación o dependencias
ci: | Cambios en la configuración de CI/CD
style: | Cambios de formato o estilo (espacios, comas, etc.)
test: | Añadir o modificar pruebas

</div></div>
<p data-start="3599" data-end="3624"><strong data-start="3599" data-end="3624">Protecciones activas:</strong></p>
<ul data-start="3625" data-end="3685">
<li data-start="3625" data-end="3654">
<p data-start="3627" data-end="3654"><code data-start="3627" data-end="3652">branch protection rules</code></p>
</li>
<li data-start="3655" data-end="3685">
<p data-start="3657" data-end="3685"><code data-start="3657" data-end="3685">status checks obligatorios</code></p>
</li>
</ul>
<hr data-start="3687" data-end="3690">
<h2 data-start="3692" data-end="3724">🧱 Procedimientos Principales</h2>
<h3 data-start="3726" data-end="3765">🔧 1. Desarrollo de funcionalidades</h3>
<pre class="overflow-visible!" data-start="3766" data-end="3933"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout develop
git checkout -b feature/&lt;slug&gt;
</span><span><span class="hljs-comment"># ... desarrollo ...</span></span><span>
git checkout develop
git merge --no-ff feature/&lt;slug&gt;
git branch -d feature/&lt;slug&gt;
</span></span></code></div></div></pre>
<h3 data-start="3935" data-end="3956">🧪 2. Preparar QA</h3>
<pre class="overflow-visible!" data-start="3957" data-end="4084"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout develop &amp;&amp; git pull
git checkout qa || git checkout -b qa
git merge --no-ff develop
git push origin qa
</span></span></code></div></div></pre>
<h3 data-start="4086" data-end="4128">📦 3. Publicar en main (Release + Tag)</h3>
<pre class="overflow-visible!" data-start="4129" data-end="4246"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout main
git merge --no-ff qa
git tag -a vX.Y.Z -m </span><span><span class="hljs-string">"Versión estable"</span></span><span>
git push origin main --tags
</span></span></code></div></div></pre>
<h3 data-start="4248" data-end="4278">🩹 4. Hotfix en producción</h3>
<pre class="overflow-visible!" data-start="4279" data-end="4466"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout main
git checkout -b hotfix/vX.Y.Z+1
</span><span><span class="hljs-comment"># ... corregir bug ...</span></span><span>
git checkout main &amp;&amp; git merge --no-ff hotfix/...
git checkout develop &amp;&amp; git merge --no-ff hotfix/...
</span></span></code></div></div></pre>
<hr data-start="4468" data-end="4471">
<h2 data-start="4473" data-end="4515">🧭 Recomendaciones y Gestión de Riesgos</h2>
<ul data-start="4517" data-end="4895">
<li data-start="4517" data-end="4582">
<p data-start="4519" data-end="4582">Activar <strong data-start="4527" data-end="4551">protecciones de rama</strong> en <code data-start="4555" data-end="4561">main</code>, <code data-start="4563" data-end="4567">qa</code> y <code data-start="4570" data-end="4579">develop</code>.</p>
</li>
<li data-start="4583" data-end="4655">
<p data-start="4585" data-end="4655">Exigir <strong data-start="4592" data-end="4609">status checks</strong> y <strong data-start="4612" data-end="4636">aprobaciones mínimas</strong> antes del merge.</p>
</li>
<li data-start="4656" data-end="4731">
<p data-start="4658" data-end="4731">Mantener <code data-start="4667" data-end="4676">develop</code> y <code data-start="4679" data-end="4685">main</code> <strong data-start="4686" data-end="4703">sincronizadas</strong> tras cada release/hotfix.</p>
</li>
<li data-start="4732" data-end="4794">
<p data-start="4734" data-end="4794">Automatizar el <strong data-start="4749" data-end="4791">versionado, tagging y notas de release</strong>.</p>
</li>
<li data-start="4795" data-end="4895">
<p data-start="4797" data-end="4833">Enfocar las revisiones de código en:</p>
<ul data-start="4836" data-end="4895">
<li data-start="4836" data-end="4849">
<p data-start="4838" data-end="4849">Seguridad</p>
</li>
<li data-start="4852" data-end="4870">
<p data-start="4854" data-end="4870">Mantenibilidad</p>
</li>
<li data-start="4873" data-end="4895">
<p data-start="4875" data-end="4895">Cobertura de tests</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4897" data-end="4900">
<p data-start="4902" data-end="5094">📘 <strong data-start="4905" data-end="4928">Resultado esperado:</strong><br data-start="4928" data-end="4931">
Una metodología de desarrollo <strong data-start="4961" data-end="4998">robusta, auditable y colaborativa</strong>, que garantiza entregas seguras, controladas y alineadas con estándares de calidad profesional.</p><!--EndFragment-->
</body>
</html>