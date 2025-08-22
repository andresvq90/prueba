import React, { useEffect, useMemo, useRef, useState } from "react";
import { motion } from "framer-motion";
import {
  Card,
  CardHeader,
  CardTitle,
  CardContent,
  CardFooter,
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Switch } from "@/components/ui/switch";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";
import { Textarea } from "@/components/ui/textarea";

// PDF libs
import jsPDF from "jspdf";
import autoTable from "jspdf-autotable";

// --- Helper: format currency
const fmt = (n, currency) =>
  new Intl.NumberFormat("es-MX", {
    style: "currency",
    currency,
    maximumFractionDigits: 2,
  }).format(n || 0);

// --- Simple Signature Pad component
function SignaturePad({ onChange }) {
  const canvasRef = useRef(null);
  const drawing = useRef(false);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;
    const dpr = window.devicePixelRatio || 1;
    const rect = canvas.getBoundingClientRect();
    canvas.width = rect.width * dpr;
    canvas.height = rect.height * dpr;
    const ctx = canvas.getContext("2d");
    ctx.scale(dpr, dpr);
    ctx.lineWidth = 2;
    ctx.lineCap = "round";
    ctx.strokeStyle = "#111827"; // gray-900
  }, []);

  const getPos = (e) => {
    const canvas = canvasRef.current;
    const rect = canvas.getBoundingClientRect();
    if (e.touches && e.touches[0]) {
      return {
        x: e.touches[0].clientX - rect.left,
        y: e.touches[0].clientY - rect.top,
      };
    }
    return { x: e.clientX - rect.left, y: e.clientY - rect.top };
  };

  const start = (e) => {
    e.preventDefault();
    drawing.current = true;
    const ctx = canvasRef.current.getContext("2d");
    const { x, y } = getPos(e);
    ctx.beginPath();
    ctx.moveTo(x, y);
  };
  const move = (e) => {
    if (!drawing.current) return;
    const ctx = canvasRef.current.getContext("2d");
    const { x, y } = getPos(e);
    ctx.lineTo(x, y);
    ctx.stroke();
  };
  const end = () => {
    if (!drawing.current) return;
    drawing.current = false;
    onChange?.(canvasRef.current.toDataURL("image/png"));
  };
  const clear = () => {
    const canvas = canvasRef.current;
    const ctx = canvas.getContext("2d");
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    onChange?.("");
  };

  return (
    <div className="space-y-2">
      <div className="rounded-2xl border border-gray-300 bg-white">
        <canvas
          ref={canvasRef}
          className="w-full h-40 rounded-2xl"
          onMouseDown={start}
          onMouseMove={move}
          onMouseUp={end}
          onMouseLeave={end}
          onTouchStart={start}
          onTouchMove={move}
          onTouchEnd={end}
        />
      </div>
      <div className="flex gap-2">
        <Button type="button" variant="secondary" onClick={clear} className="bg-gray-100">Borrar</Button>
      </div>
    </div>
  );
}

// Seed procedures (editable en pestaña Gestión)
const seedProcedures = [
  { id: "endo-premolar", name: "Endodoncia premolar", prices: { sin: 3800, con: 2600 } },
  { id: "blanqueamiento", name: "Blanqueamiento", prices: { sin: 2200, con: 1800 } },
  { id: "extraccion-simple", name: "Extracción simple", prices: { sin: 1500, con: 900 } },
  { id: "corona-zirconia", name: "Corona de zirconia", prices: { sin: 6800, con: 4800 } },
  { id: "implante", name: "Implante dental", prices: { sin: 18000, con: 14000 } },
];

// Heurística simple para sugerir orden / fases
function suggestPlan(items) {
  const categories = {
    infeccion: [/endo|endodon/i],
    extracciones: [/extracci/],
    cirugia: [/implante|injerto/i],
    protesis: [/corona|puente|inlay|onlay|carilla|provisional/i],
    estetica: [/blanque/i],
    periodoncia: [/curetaje|periodon/i],
  };
  const catOf = (name) => {
    for (const [cat, regs] of Object.entries(categories)) {
      if (regs.some((r) => r.test(name))) return cat;
    }
    return "otros";
  };
  const grouped = items.reduce((acc, it) => {
    const c = catOf(it.name);
    acc[c] = acc[c] || [];
    acc[c].push(it);
    return acc;
  }, {});

  const fases = [];
  if (grouped.infeccion || grouped.periodoncia || grouped.extracciones) {
    fases.push({
      titulo: "Fase 1: Control y urgencias",
      items: [
        ...(grouped.infeccion || []),
        ...(grouped.extracciones || []),
        ...(grouped.periodoncia || []),
      ],
      nota: "Resolver dolor/infección y estabilizar tejidos.",
    });
  }
  if (grouped.cirugia) {
    fases.push({
      titulo: "Fase 2: Cirugía/Implantes",
      items: grouped.cirugia,
      nota: "Colocación de implantes / injertos según plan.",
    });
  }
  if (grouped.protesis) {
    fases.push({
      titulo: "Fase 3: Rehabilitación protésica",
      items: grouped.protesis,
      nota: "Coronas, provisionales y prótesis definitivas.",
    });
  }
  if (grouped.estetica) {
    fases.push({
      titulo: "Fase 4: Estética",
      items: grouped.estetica,
      nota: "Blanqueamiento y acabados finales.",
    });
  }
  if (!fases.length) {
    fases.push({ titulo: "Plan sugerido", items: items, nota: "Ordenar según prioridad clínica." });
  }
  return fases;
}

export default function AppCotizacionesQuirogaDentalPDF() {
  const [procedures, setProcedures] = useState(() => {
    try {
      const saved = localStorage.getItem("qd_procedures");
      return saved ? JSON.parse(saved) : seedProcedures;
    } catch {
      return seedProcedures;
    }
  });

  // Cotización state
  const [selected, setSelected] = useState([]); // {id, name, qty}
  const [hasInsurance, setHasInsurance] = useState(false);
  const [discountPct, setDiscountPct] = useState(0);
  const [currency, setCurrency] = useState("MXN");
  const [tipoCambio, setTipoCambio] = useState(18.0);
  const [patientView, setPatientView] = useState(false);
  const [folio, setFolio] = useState("");
  const [patientName, setPatientName] = useState("");
  const [quoteDate, setQuoteDate] = useState(() => new Date().toISOString().slice(0, 10));
  const [signatureData, setSignatureData] = useState("");
  const [diagText, setDiagText] = useState("");
  const [imagePreview, setImagePreview] = useState("");
  const [aiNotes, setAiNotes] = useState(null);
  const [searchTerm, setSearchTerm] = useState("");

  // Branding
  const [brandLogo, setBrandLogo] = useState("");
  const [clinicName, setClinicName] = useState("Quiroga Dental");
  const [clinicContact, setClinicContact] = useState("Zaragoza • Tel: 915 777 21 00 • @QuirogaDental");

  useEffect(() => {
    localStorage.setItem("qd_procedures", JSON.stringify(procedures));
  }, [procedures]);

  // Compute items with price per insurance & currency
  const itemsPriced = useMemo(() => {
    const rate = currency === "USD" ? 1 / (tipoCambio || 1) : 1;
    return selected.map((it) => {
      const p = procedures.find((x) => x.id === it.id);
      const base = hasInsurance ? p?.prices?.con || 0 : p?.prices?.sin || 0;
      const unit = base * rate;
      return { ...it, name: p?.name || it.name, unitPrice: unit, lineTotal: unit * (it.qty || 1) };
    });
  }, [selected, hasInsurance, currency, tipoCambio, procedures]);

  const subtotal = useMemo(() => itemsPriced.reduce((a, b) => a + b.lineTotal, 0), [itemsPriced]);
  const discount = useMemo(() => (Math.min(Math.max(discountPct, 0), 100) / 100) * subtotal, [discountPct, subtotal]);
  const total = useMemo(() => subtotal - discount, [subtotal, discount]);

  const addProc = (procId) => {
    setSelected((prev) => {
      const already = prev.find((p) => p.id === procId);
      if (already) {
        return prev.map((p) => (p.id === procId ? { ...p, qty: (p.qty || 1) + 1 } : p));
      }
      return [...prev, { id: procId, qty: 1 }];
    });
  };

  const removeProc = (procId) => setSelected((prev) => prev.filter((p) => p.id !== procId));

  const updateQty = (procId, qty) =>
    setSelected((prev) => prev.map((p) => (p.id === procId ? { ...p, qty: Math.max(1, Number(qty) || 1) } : p)));

  const resetQuote = () => {
    setSelected([]);
    setDiscountPct(0);
    setPatientName("");
    setFolio("");
    setQuoteDate(new Date().toISOString().slice(0, 10));
    setSignatureData("");
    setDiagText("");
    setImagePreview("");
    setAiNotes(null);
  };

  const searchResults = useMemo(() => {
    const q = (searchTerm || "").toLowerCase().trim();
    if (!q) return procedures;
    return procedures.filter(p => p.name.toLowerCase().includes(q) || p.id.toLowerCase().includes(q));
  }, [procedures, searchTerm]);

  const handleUploadImage = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const url = URL.createObjectURL(file);
    setImagePreview(url);
  };

  const handleUploadLogo = (e) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => setBrandLogo(reader.result);
    reader.readAsDataURL(file);
  };

  const runDrQai = () => {
    const fases = suggestPlan(itemsPriced.map((i) => ({ name: i.name, qty: i.qty })));
    const obs = [];
    const t = diagText.toLowerCase();
    if (/(dolor|infecci|absceso)/.test(t)) obs.push("Priorizar control del dolor e infección.");
    if (/(periodon|sangrado|placa|bolsa)/.test(t)) obs.push("Revisar periodoncia: profilaxis/curetaje antes de rehabilitar.");
    if (/(fractura|fisura)/.test(t)) obs.push("Evaluar restauración o corona posterior a estabilización.");
    if (/(desgaste|bruxismo)/.test(t)) obs.push("Considerar férula de descarga tras rehabilitación.");
    if (!obs.length) obs.push("Orden sugerido; ajustar al diagnóstico clínico.");

    const imgHint = imagePreview ? "Se detecta imagen cargada." : "Sin imagen cargada.";
    setAiNotes({ fases, obs, imgHint });
  };

  const validityText =
    "Esta cotización es válida por 20 días. En caso de cotización en dólares, el costo se ajustará al tipo de cambio del día de pago.";

  // --- Exportación a PDF con jsPDF + autoTable
  const exportPdf = () => {
    const doc = new jsPDF({ unit: "pt", format: "letter" });
    const marginX = 48; // 0.66in
    let y = 48;

    // Logo
    if (brandLogo) {
      try { doc.addImage(brandLogo, 'PNG', marginX, y, 120, 50); } catch {}
    }

    // Encabezado clínica
    doc.setFont('Helvetica', 'bold');
    doc.setFontSize(16);
    doc.text(clinicName || 'Quiroga Dental', marginX + (brandLogo ? 140 : 0), y + 18);
    doc.setFont('Helvetica', 'normal');
    doc.setFontSize(10);
    doc.setTextColor(80);
    doc.text(clinicContact || '', marginX + (brandLogo ? 140 : 0), y + 36);

    y += 70;

    // Título
    doc.setTextColor(0);
    doc.setFont('Helvetica', 'bold');
    doc.setFontSize(14);
    doc.text('Cotización Dental Inteligente', marginX, y);
    y += 14;

    // Datos del paciente
    doc.setFont('Helvetica', 'normal');
    doc.setFontSize(11);
    const datos = [
      `Paciente: ${patientName || '(Paciente)'}`,
      `Folio: ${folio || '-'}`,
      `Fecha: ${quoteDate}`,
      `Condición: ${hasInsurance ? 'Con aseguranza' : 'Sin aseguranza'}`,
    ];
    datos.forEach((t) => { doc.text(t, marginX, y += 16); });
    y += 8;

    // Tabla de items
    const rows = itemsPriced.map(it => [it.name, String(it.qty), fmt(it.unitPrice, currency), fmt(it.lineTotal, currency)]);
    autoTable(doc, {
      startY: y,
      head: [["Procedimiento", "Cant.", "Unitario", "Importe"]],
      body: rows,
      styles: { font: 'Helvetica', fontSize: 10 },
      headStyles: { fillColor: [24, 119, 242], textColor: 255 },
      theme: 'grid',
      columnStyles: { 1: { halign: 'right', cellWidth: 50 }, 2: { halign: 'right', cellWidth: 90 }, 3: { halign: 'right', cellWidth: 100 } },
    });

    let afterTableY = doc.lastAutoTable ? doc.lastAutoTable.finalY : y;

    // Totales
    afterTableY += 12;
    doc.setFont('Helvetica', 'normal');
    doc.setFontSize(11);
    doc.text(`Subtotal: ${fmt(subtotal, currency)}`, marginX + 260, afterTableY);
    afterTableY += 16;
    doc.text(`Descuento (${Math.min(Math.max(discountPct, 0), 100)}%): - ${fmt(discount, currency)}`, marginX + 260, afterTableY);
    afterTableY += 18;
    doc.setFont('Helvetica', 'bold');
    doc.text(`Total: ${fmt(total, currency)}`, marginX + 260, afterTableY);

    // Validez
    afterTableY += 26;
    doc.setFont('Helvetica', 'normal');
    doc.setFontSize(10);
    doc.setTextColor(60);
    const split = doc.splitTextToSize(`Validez: ${validityText}`, 520);
    doc.text(split, marginX, afterTableY);

    // Firma
    afterTableY += 40 + split.length * 12;
    if (signatureData) {
      try { doc.addImage(signatureData, 'PNG', marginX, afterTableY - 10, 160, 60); } catch {}
    }
    doc.setTextColor(0);
    doc.line(marginX, afterTableY + 60, marginX + 220, afterTableY + 60);
    doc.text('Firma del paciente', marginX, afterTableY + 76);

    // Guardar
    doc.save(`Cotizacion_${(patientName || 'Paciente').replace(/\s+/g,'_')}_${quoteDate}.pdf`);
  };

  return (
    <div className="min-h-screen w-full bg-[#F0F2F5] text-gray-900">
      {/* Facebook-styled top bar */}
      <header className="sticky top-0 z-30 bg-[#1877F2] text-white shadow">
        <div className="mx-auto max-w-7xl px-4 py-3 flex items-center gap-3">
          <div className="h-9 w-9 rounded-full bg-white/10 grid place-items-center font-bold">QD</div>
          <div>
            <h1 className="text-lg font-semibold leading-5">{clinicName}</h1>
            <p className="text-xs opacity-90">App de Cotizaciones Dentales Inteligentes</p>
          </div>
          <div className="ml-auto flex items-center gap-2">
            <Button onClick={() => window.print()} className="hidden md:inline-flex bg-[#42B72A] hover:bg-[#36A420] text-white border-none">Imprimir</Button>
            <Button variant="secondary" className="bg-white text-[#1877F2] hover:bg-white/90" onClick={() => setPatientView((v) => !v)}>
              {patientView ? "Volver a vista completa" : "Vista de paciente"}
            </Button>
          </div>
        </div>
      </header>

      {/* Content */}
      <main className="mx-auto max-w-7xl p-4 md:p-6">
        <style>{`
          @media print { .no-print { display: none !important; } .print-only { display: block !important; } body, html { background: white; } }
        `}</style>

        <Tabs defaultValue="cotizacion" className="w-full">
          <TabsList className="no-print flex-wrap bg-white">
            <TabsTrigger value="cotizacion">Cotización</TabsTrigger>
            <TabsTrigger value="gestion">Gestión de procedimientos</TabsTrigger>
            <TabsTrigger value="ayuda">Asistencia IA (Dr.Qai)</TabsTrigger>
          </TabsList>

          {/* COTIZACIÓN */}
          <TabsContent value="cotizacion">
            <div className="grid gap-4 md:grid-cols-3">
              {/* Panel izquierdo: Configuración y datos */}
              <motion.div initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
                <Card className="no-print">
                  <CardHeader>
                    <CardTitle className="text-[#1877F2]">Configuración</CardTitle>
                    <p className="text-xs text-gray-500">Datos de la cotización y marca de la clínica</p>
                  </CardHeader>
                  <CardContent className="space-y-4">
                    <div className="flex items-center justify-between">
                      <Label>¿Paciente con aseguranza?</Label>
                      <Switch checked={hasInsurance} onCheckedChange={setHasInsurance} />
                    </div>
                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <Label>Moneda</Label>
                        <select className="mt-1 w-full rounded-xl border px-3 py-2" value={currency} onChange={(e) => setCurrency(e.target.value)}>
                          <option value="MXN">MXN</option>
                          <option value="USD">USD</option>
                        </select>
                      </div>
                      <div>
                        <Label>Tipo de cambio</Label>
                        <Input type="number" step="0.01" value={tipoCambio} onChange={(e) => setTipoCambio(Number(e.target.value) || 0)} />
                        <p className="text-xs text-gray-500 mt-1">Se usa al convertir MXN → USD</p>
                      </div>
                    </div>
                    <div>
                      <Label>Descuento (%)</Label>
                      <Input type="number" min={0} max={100} value={discountPct} onChange={(e) => setDiscountPct(Number(e.target.value) || 0)} />
                    </div>
                    <div className="grid grid-cols-2 gap-3">
                      <div>
                        <Label>Nombre del paciente</Label>
                        <Input value={patientName} onChange={(e) => setPatientName(e.target.value)} />
                      </div>
                      <div>
                        <Label>N.º de folio</Label>
                        <Input value={folio} onChange={(e) => setFolio(e.target.value)} />
                      </div>
                      <div>
                        <Label>Fecha</Label>
                        <Input type="date" value={quoteDate} onChange={(e) => setQuoteDate(e.target.value)} />
                      </div>
                    </div>
                    <div className="grid grid-cols-2 gap-3 pt-2 border-t">
                      <div>
                        <Label>Nombre de la clínica</Label>
                        <Input value={clinicName} onChange={(e) => setClinicName(e.target.value)} />
                      </div>
                      <div>
                        <Label>Contacto/Notas de marca</Label>
                        <Input value={clinicContact} onChange={(e) => setClinicContact(e.target.value)} />
                      </div>
                      <div className="col-span-2">
                        <Label>Logo de marca (PNG/JPG)</Label>
                        <Input type="file" accept="image/*" onChange={handleUploadLogo} />
                        {brandLogo && (<img src={brandLogo} alt="Logo" className="mt-2 h-12 object-contain" />)}
                      </div>
                    </div>
                  </CardContent>
                  <CardFooter className="justify-between">
                    <Button variant="secondary" className="bg-gray-100" onClick={resetQuote}>Limpiar</Button>
                  </CardFooter>
                </Card>

                <Card className="mt-4 no-print">
                  <CardHeader>
                    <CardTitle className="text-[#1877F2]">Selección rápida</CardTitle>
                  </CardHeader>
                  <CardContent className="space-y-3">
                    <div className="grid gap-2">
                      <Label>Buscar procedimiento</Label>
                      <Input placeholder="Escribe para buscar por nombre o ID" value={searchTerm} onChange={(e) => setSearchTerm(e.target.value)} />
                    </div>
                    <div className="flex flex-wrap gap-2">
                      {searchResults.slice(0, 12).map((p) => (
                        <Button key={p.id} onClick={() => addProc(p.id)} className="bg-[#1877F2] hover:bg-[#166FE0]" title={`Agregar: ${p.name}`}>
                          {p.name}
                        </Button>
                      ))}
                    </div>
                    {searchResults.length > 12 && (
                      <p className="text-xs text-gray-500">Mostrando 12 de {searchResults.length} resultados. Especifica más tu búsqueda para ver otros.</p>
                    )}
                  </CardContent>
                </Card>

                <Card className="mt-4">
                  <CardHeader>
                    <CardTitle className="text-[#1877F2]">Firma electrónica</CardTitle>
                  </CardHeader>
                  <CardContent>
                    <SignaturePad onChange={setSignatureData} />
                    <p className="text-xs text-gray-500 mt-2">La firma aparecerá en la vista de paciente e impresión y se incluye en el PDF.</p>
                  </CardContent>
                </Card>
              </motion.div>

              {/* Panel centro: Lista seleccionada */}
              <motion.div className="md:col-span-2" initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
                <Card>
                  <CardHeader>
                    <CardTitle className="flex items-center justify-between">
                      <span className="text-[#1877F2]">Cotización</span>
                      <span className="text-sm font-normal text-gray-500">{hasInsurance ? "Con aseguranza" : "Sin aseguranza"}</span>
                    </CardTitle>
                  </CardHeader>
                  <CardContent>
                    {/* Encabezado paciente (para impresión) */}
                    <div className="grid gap-2 print-only">
                      <h2 className="text-xl font-semibold">{clinicName}</h2>
                      <div className="text-sm text-gray-700">Cotización para: <strong>{patientName || "(Paciente)"}</strong></div>
                      <div className="text-sm text-gray-700">Folio: <strong>{folio || "-"}</strong> • Fecha: <strong>{quoteDate}</strong></div>
                    </div>

                    {/* Tabla de items */}
                    <div className="overflow-x-auto rounded-xl border mt-3">
                      <table className="w-full text-sm">
                        <thead className="bg-[#1877F2] text-white">
                          <tr>
                            <th className="px-3 py-2 text-left">Procedimiento</th>
                            <th className="px-3 py-2 text-right">Cantidad</th>
                            <th className="px-3 py-2 text-right">Precio unitario</th>
                            <th className="px-3 py-2 text-right">Importe</th>
                            <th className="px-3 py-2 text-right no-print">Acciones</th>
                          </tr>
                        </thead>
                        <tbody>
                          {itemsPriced.length === 0 ? (
                            <tr>
                              <td colSpan={5} className="px-3 py-6 text-center text-gray-500">Agrega procedimientos desde “Selección rápida” o “Gestión de procedimientos”.</td>
                            </tr>
                          ) : (
                            itemsPriced.map((it) => (
                              <tr key={it.id} className="odd:bg-white even:bg-gray-50">
                                <td className="px-3 py-2">{it.name}</td>
                                <td className="px-3 py-2 text-right">
                                  <Input className="no-print w-20 text-right" type="number" min={1} value={it.qty} onChange={(e) => updateQty(it.id, e.target.value)} />
                                  <span className="print-only">{it.qty}</span>
                                </td>
                                <td className="px-3 py-2 text-right">{fmt(it.unitPrice, currency)}</td>
                                <td className="px-3 py-2 text-right font-medium">{fmt(it.lineTotal, currency)}</td>
                                <td className="px-3 py-2 text-right no-print">
                                  <Button variant="outline" onClick={() => removeProc(it.id)}>Eliminar</Button>
                                </td>
                              </tr>
                            ))
                          )}
                        </tbody>
                      </table>
                    </div>

                    {/* Totales */}
                    <div className="mt-4 grid gap-1 text-sm md:flex md:justify-end">
                      <div className="flex justify-between md:min-w-[360px]"><span className="text-gray-600">Subtotal</span><span className="font-medium">{fmt(subtotal, currency)}</span></div>
                      <div className="flex justify-between md:min-w-[360px]"><span className="text-gray-600">Descuento ({Math.min(Math.max(discountPct, 0), 100)}%)</span><span className="font-medium">- {fmt(discount, currency)}</span></div>
                      <div className="flex justify-between md:min-w-[360px] text-lg"><span className="font-semibold">Total</span><span className="font-bold text-[#1877F2]">{fmt(total, currency)}</span></div>
                    </div>

                    {/* Mensaje de validez */}
                    <div className="mt-4 rounded-xl border border-[#1877F2]/30 bg-white p-3 text-sm">
                      <p className="text-gray-700"><strong>Validez:</strong> {validityText}</p>
                    </div>

                    {/* Sugerencias Dr.Qai dentro de Cotización */}
                    {aiNotes && (
                      <div className="mt-4 space-y-4">
                        <div className="rounded-xl border p-3">
                          <h3 className="font-semibold text-[#1877F2] mb-2">Plan recomendado (Dr.Qai)</h3>
                          <div className="space-y-3">
                            {aiNotes.fases.map((f, idx) => (
                              <div key={idx} className="rounded-lg bg-gray-50 p-3">
                                <div className="font-medium">{f.titulo}</div>
                                <ul className="list-disc list-inside text-sm text-gray-700">
                                  {f.items.map((it, i) => (<li key={i}>{it.qty > 1 ? `${it.qty}× ` : ""}{it.name}</li>))}
                                </ul>
                                <div className="text-xs text-gray-500 mt-1">{f.nota}</div>
                              </div>
                            ))}
                          </div>
                        </div>
                        <div className="rounded-xl border p-3">
                          <h3 className="font-semibold text-[#1877F2] mb-2">Sugerencias de paquetes/fases</h3>
                          <p className="text-sm text-gray-700">Divide el tratamiento por fases según el plan recomendado para facilitar pagos y logística clínica.</p>
                        </div>
                      </div>
                    )}
                  </CardContent>
                  <CardFooter className="no-print flex flex-wrap gap-2">
                    <Button onClick={() => setPatientView(true)} className="bg-[#1877F2] hover:bg-[#166FE0]">Vista de paciente</Button>
                    <Button onClick={() => window.print()} className="bg-[#42B72A] hover:bg-[#36A420]">Imprimir</Button>
                    <Button onClick={runDrQai} className="bg-[#1877F2] hover:bg-[#166FE0]">Dr.Qai</Button>
                    <Button onClick={exportPdf} className="bg-[#1877F2] hover:bg-[#166FE0]">Exportar PDF</Button>
                  </CardFooter>
                </Card>
              </motion.div>
            </div>
          </TabsContent>

          {/* GESTIÓN */}
          <TabsContent value="gestion">
            <div className="grid gap-4 md:grid-cols-2">
              <Card>
                <CardHeader>
                  <CardTitle className="text-[#1877F2]">Agregar / Editar procedimiento</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3">
                  <ProcForm onSave={(proc) => {
                    setProcedures((prev) => {
                      const exists = prev.some((p) => p.id === proc.id);
                      if (exists) return prev.map((p) => (p.id === proc.id ? proc : p));
                      return [...prev, proc];
                    });
                  }} />
                </CardContent>
              </Card>

              <Card>
                <CardHeader>
                  <CardTitle className="text-[#1877F2]">Procedimientos actuales</CardTitle>
                </CardHeader>
                <CardContent>
                  <div className="overflow-x-auto rounded-xl border">
                    <table className="w-full text-sm">
                      <thead className="bg-gray-50">
                        <tr>
                          <th className="px-3 py-2 text-left">ID</th>
                          <th className="px-3 py-2 text-left">Nombre</th>
                          <th className="px-3 py-2 text-right">Precio sin</th>
                          <th className="px-3 py-2 text-right">Precio con</th>
                          <th className="px-3 py-2 text-right">Acciones</th>
                        </tr>
                      </thead>
                      <tbody>
                        {procedures.map((p) => (
                          <tr key={p.id} className="odd:bg-white even:bg-gray-50">
                            <td className="px-3 py-2 font-mono text-xs">{p.id}</td>
                            <td className="px-3 py-2">{p.name}</td>
                            <td className="px-3 py-2 text-right">{fmt(p.prices.sin, "MXN")}</td>
                            <td className="px-3 py-2 text-right">{fmt(p.prices.con, "MXN")}</td>
                            <td className="px-3 py-2 text-right space-x-2">
                              <Button variant="outline" onClick={() => addProc(p.id)} className="no-print">Agregar</Button>
                              <Button variant="destructive" className="no-print" onClick={() => setProcedures((prev) => prev.filter((x) => x.id !== p.id))}>Eliminar</Button>
                            </td>
                          </tr>
                        ))}
                      </tbody>
                    </table>
                  </div>
                </CardContent>
              </Card>
            </div>
          </TabsContent>

          {/* ASISTENCIA IA */}
          <TabsContent value="ayuda">
            <div className="grid gap-4 md:grid-cols-3">
              <Card className="md:col-span-2">
                <CardHeader>
                  <CardTitle className="text-[#1877F2] flex items-center gap-2">Dr.Qai <span className="text-xs font-normal text-gray-500">Asistencia simulada en dispositivo</span></CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="grid gap-3 md:grid-cols-2">
                    <div>
                      <Label>Diagnóstico (texto)</Label>
                      <Textarea placeholder="Escribe hallazgos, dolor, Rx, etc." value={diagText} onChange={(e) => setDiagText(e.target.value)} />
                    </div>
                    <div>
                      <Label>Subir diagnóstico (imagen)</Label>
                      <Input type="file" accept="image/*" onChange={handleUploadImage} />
                      {imagePreview && (<img src={imagePreview} alt="Diagnóstico" className="mt-2 h-40 rounded-xl border object-contain bg-white" />)}
                    </div>
                  </div>
                  <div className="flex gap-2"><Button className="bg-[#1877F2] hover:bg-[#166FE0]" onClick={runDrQai}>Analizar con Dr.Qai</Button></div>

                  {aiNotes && (
                    <div className="space-y-4">
                      <div className="rounded-xl border p-3">
                        <h3 className="font-semibold text-[#1877F2] mb-2">Plan recomendado</h3>
                        <div className="space-y-3">
                          {aiNotes.fases.map((f, idx) => (
                            <div key={idx} className="rounded-lg bg-gray-50 p-3">
                              <div className="font-medium">{f.titulo}</div>
                              <ul className="list-disc list-inside text-sm text-gray-700">
                                {f.items.map((it, i) => (<li key={i}>{it.qty > 1 ? `${it.qty}× ` : ""}{it.name}</li>))}
                              </ul>
                              <div className="text-xs text-gray-500 mt-1">{f.nota}</div>
                            </div>
                          ))}
                        </div>
                      </div>
                      <div className="rounded-xl border p-3">
                        <h3 className="font-semibold text-[#1877F2] mb-2">Observaciones</h3>
                        <ul className="list-disc list-inside text-sm text-gray-700">
                          {aiNotes.obs.map((o, i) => (<li key={i}>{o}</li>))}
                        </ul>
                        <p className="text-xs text-gray-500 mt-2">{aiNotes.imgHint}</p>
                      </div>
                    </div>
                  )}
                </CardContent>
              </Card>

              <Card>
                <CardHeader><CardTitle className="text-[#1877F2]">Tips de uso</CardTitle></CardHeader>
                <CardContent className="text-sm space-y-2">
                  <p>• Actualiza tus precios en “Gestión”. Se guardan localmente (navegador).</p>
                  <p>• Usa “Vista de paciente” para mostrar solo el resumen final y firma.</p>
                  <p>• Cambia MXN/USD y define el tipo de cambio vigente.</p>
                  <p>• “Exportar PDF” genera un archivo con tu logo, datos y firma.</p>
                </CardContent>
              </Card>
            </div>
          </TabsContent>
        </Tabs>

        {/* Vista de Paciente - modal-like (sin menús) */}
        {patientView && (
          <div className="fixed inset-0 z-40 bg-black/50 grid place-items-center p-4 no-print">
            <div className="w-full max-w-3xl bg-white rounded-2xl shadow-2xl">
              <div className="flex items-center justify-between px-5 py-4 border-b">
                <div>
                  <div className="text-[#1877F2] font-semibold">{clinicName}</div>
                  <div className="text-xs text-gray-500">Cotización para paciente</div>
                </div>
                <div className="flex gap-2">
                  <Button variant="outline" onClick={() => window.print()}>Imprimir</Button>
                  <Button onClick={() => setPatientView(false)} className="bg-[#1877F2] hover:bg-[#166FE0]">Cerrar</Button>
                </div>
              </div>
              <div className="p-5 space-y-3">
                <div className="grid gap-1 text-sm text-gray-700">
                  <div><span className="font-medium">Paciente:</span> {patientName || "(Paciente)"}</div>
                  <div><span className="font-medium">Folio:</span> {folio || "-"} • <span className="font-medium">Fecha:</span> {quoteDate}</div>
                  <div><span className="font-medium">Condición:</span> {hasInsurance ? "Con aseguranza" : "Sin aseguranza"}</div>
                </div>

                <div className="overflow-x-auto rounded-xl border mt-2">
                  <table className="w-full text-sm">
                    <thead className="bg-gray-50">
                      <tr>
                        <th className="px-3 py-2 text-left">Procedimiento</th>
                        <th className="px-3 py-2 text-right">Cantidad</th>
                        <th className="px-3 py-2 text-right">Importe</th>
                      </tr>
                    </thead>
                    <tbody>
                      {itemsPriced.map((it) => (
                        <tr key={it.id} className="odd:bg-white even:bg-gray-50">
                          <td className="px-3 py-2">{it.name}</td>
                          <td className="px-3 py-2 text-right">{it.qty}</td>
                          <td className="px-3 py-2 text-right">{fmt(it.lineTotal, currency)}</td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>

                <div className="flex justify-end text-sm">
                  <div className="min-w-[320px] space-y-1">
                    <div className="flex justify-between"><span className="text-gray-600">Subtotal</span><span className="font-medium">{fmt(subtotal, currency)}</span></div>
                    <div className="flex justify-between"><span className="text-gray-600">Descuento</span><span className="font-medium">- {fmt(discount, currency)}</span></div>
                    <div className="flex justify-between text-lg"><span className="font-semibold">Total</span><span className="font-bold text-[#1877F2]">{fmt(total, currency)}</span></div>
                  </div>
                </div>

                <div className="rounded-xl border p-3 text-sm"><strong>Validez:</strong> {validityText}</div>

                <div className="grid place-items-start pt-2">
                  {signatureData ? (
                    <div>
                      <img src={signatureData} alt="Firma" className="h-20" />
                      <div className="border-t mt-1 text-xs text-gray-600 pt-1 w-56">Firma del paciente</div>
                    </div>
                  ) : (
                    <div className="text-xs text-gray-500">(Sin firma capturada)</div>
                  )}
                </div>
              </div>
            </div>
          </div>
        )}
      </main>
    </div>
  );
}

// --- Form to add/edit procedures
function ProcForm({ onSave }) {
  const [id, setId] = useState("");
  const [name, setName] = useState("");
  const [sin, setSin] = useState(0);
  const [con, setCon] = useState(0);

  const reset = () => {
    setId("");
    setName("");
    setSin(0);
    setCon(0);
  };

  return (
    <form
      className="space-y-3"
      onSubmit={(e) => {
        e.preventDefault();
        if (!id || !name) return;
        onSave?.({ id, name, prices: { sin: Number(sin) || 0, con: Number(con) || 0 } });
        reset();
      }}
    >
      <div className="grid grid-cols-2 gap-3">
        <div>
          <Label>ID único</Label>
          <Input placeholder="ej: corona-zirconia" value={id} onChange={(e) => setId(e.target.value)} />
        </div>
        <div>
          <Label>Nombre</Label>
          <Input placeholder="ej: Corona de zirconia" value={name} onChange={(e) => setName(e.target.value)} />
        </div>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <div>
          <Label>Precio sin aseguranza (MXN)</Label>
          <Input type="number" step="0.01" value={sin} onChange={(e) => setSin(e.target.value)} />
        </div>
        <div>
          <Label>Precio con aseguranza (MXN)</Label>
          <Input type="number" step="0.01" value={con} onChange={(e) => setCon(e.target.value)} />
        </div>
      </div>
      <div className="flex gap-2">
        <Button type="submit" className="bg-[#1877F2] hover:bg-[#166FE0]">Guardar</Button>
        <Button type="button" variant="secondary" className="bg-gray-100" onClick={reset}>Limpiar</Button>
      </div>
    </form>
  );
}
