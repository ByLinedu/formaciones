import fs from "node:fs";
import Ajv2020 from "ajv/dist/2020.js";
import addFormats from "ajv-formats";

const data = JSON.parse(fs.readFileSync("cursos.json", "utf8"));
const schema = JSON.parse(fs.readFileSync("cursos.schema.json", "utf8"));

const ajv = new Ajv2020({ allErrors: true });
addFormats(ajv);
const validate = ajv.compile(schema);

const errors = [];
if (!validate(data)) {
  errors.push(...validate.errors.map(e => `${e.instancePath || "/"}: ${e.message}`));
}

const ids = new Set();
for (const c of data.cursos ?? []) {
  if (ids.has(c.id)) errors.push(`ID duplicado: ${c.id}`);
  ids.add(c.id);

  if (c.edades?.min != null && c.edades?.max != null && c.edades.min > c.edades.max) {
    errors.push(`${c.id}: edades.min (${c.edades.min}) > edades.max (${c.edades.max})`);
  }
  const dest = c.cta?.destino;
  if (c.estado === "disponible" && dest && !c.enlaces?.[dest]) {
    errors.push(`${c.id}: estado "disponible" sin enlace para cta.destino="${dest}"`);
  }
}

if (errors.length) {
  console.error("❌ Validación fallida:\n- " + errors.join("\n- "));
  process.exit(1);
}
console.log(`✅ cursos.json válido (${data.cursos.length} cursos).`);