import React, { useState, useEffect, useRef } from 'react';
import { 
  Building, 
  Users, 
  Upload, 
  Bot, 
  MessageSquare, 
  Briefcase, 
  TrendingUp, 
  Plus, 
  Search, 
  ChevronRight, 
  FileText, 
  CheckCircle2, 
  AlertCircle, 
  Sparkles, 
  Send, 
  MapPin, 
  DollarSign, 
  Phone, 
  Mail, 
  Calendar,
  Layers,
  FileSpreadsheet,
  RefreshCw,
  X,
  Edit2,
  Trash2,
  FileDown
} from 'lucide-react';

// API Configuration
const apiKey = ""; // La plataforma inyectará la clave aquí automáticamente o puedes asignarla localmente.

// Mock Inicial de Leads (Contexto Colombiano)
const INITIAL_LEADS = [
  {
    id: "lead-1",
    name: "Alejandra Restrepo",
    phone: "+57 312 456 7890",
    email: "alejandra.res@gmail.com",
    city: "Medellín",
    neighborhood: "El Poblado",
    projectType: "Remodelación de Cocina de Lujo",
    budget: 35000000, // COP
    stage: "visita_tecnica",
    notes: "Desea cambiar mesones por cuarzo calacatta, rediseñar gabinetes en RH verde salvia e iluminación LED indirecta. Edificio estrato 6.",
    aiScore: 92,
    aiQualification: "Lead muy calificado. Presupuesto realista para el alcance solicitado. Interés de inicio inmediato.",
    createdAt: "2026-05-20"
  },
  {
    id: "lead-2",
    name: "Carlos Mario Gómez",
    phone: "+57 300 765 4321",
    email: "carlosmario@outlook.com",
    city: "Bogotá",
    neighborhood: "Cedritos",
    projectType: "Remodelación Completa de Apartamento",
    budget: 85000000, // COP
    stage: "cotizacion_enviada",
    notes: "Apartamento de 80m2. Requiere cambio de pisos a PVC tipo madera, remodelación de 2 baños completos y pintura general (obra blanca).",
    aiScore: 85,
    aiQualification: "Cliente con urgencia por mudanza. Evaluando opciones de financiamiento. Se recomienda seguimiento de propuesta técnica.",
    createdAt: "2026-05-22"
  },
  {
    id: "lead-3",
    name: "Felipe Echeverry",
    phone: "+57 315 987 6543",
    email: "felipe.eche@yahoo.com",
    city: "Cali",
    neighborhood: "Ciudad Jardín",
    projectType: "Zona Social y Terraza (Barbacoa)",
    budget: 22000000, // COP
    stage: "contacto_inicial",
    notes: "Quiere instalar un techo corredizo de policarbonato, barra en concreto pulido y enchape rústico en muro principal.",
    aiScore: 68,
    aiQualification: "Interés exploratorio. Presupuesto moderado. Requiere asesoría en materiales para optimizar costos de importación.",
    createdAt: "2026-05-24"
  },
  {
    id: "lead-4",
    name: "María Camila Torres",
    phone: "+57 310 222 1100",
    email: "mcamila@disenoyvida.co",
    city: "Barranquilla",
    neighborhood: "Villa Santos",
    projectType: "Remodelación de Baño Principal",
    budget: 12000000, // COP
    stage: "contrato_firmado",
    notes: "Instalación de nicho en ducha con iluminación, grifería negra mate y revestimiento en porcelanato de gran formato.",
    aiScore: 95,
    aiQualification: "Contrato cerrado. Programando compra de materiales en distribuidor local. Cuidado con la humedad costera.",
    createdAt: "2026-05-18"
  }
];

const STAGES = {
  contacto_inicial: { label: "Contacto Inicial", color: "bg-blue-50 text-blue-700 border-blue-200" },
  visita_tecnica: { label: "Visita Técnica", color: "bg-amber-50 text-amber-700 border-amber-200" },
  cotizacion_enviada: { label: "Cotización Enviada", color: "bg-purple-50 text-purple-700 border-purple-200" },
  contrato_firmado: { label: "Contrato Firmado", color: "bg-emerald-50 text-emerald-700 border-emerald-200" },
  obra_ejecucion: { label: "Obra en Ejecución", color: "bg-orange-50 text-orange-700 border-orange-200" }
};

export default function App() {
  const [activeTab, setActiveTab] = useState('dashboard');
  const [leads, setLeads] = useState(() => {
    const saved = localStorage.getItem('crm_remodelacion_leads');
    return saved ? JSON.parse(saved) : INITIAL_LEADS;
  });
  const [selectedLead, setSelectedLead] = useState(null);
  const [searchTerm, setSearchTerm] = useState('');
  const [isNewLeadModalOpen, setIsNewLeadModalOpen] = useState(false);
  const [parsingText, setParsingText] = useState('');
  const [isParsing, setIsParsing] = useState(false);
  const [isFileReading, setIsFileReading] = useState(false);
  const [loadedLibraries, setLoadedLibraries] = useState({ pdf: false, xlsx: false });
  const [toast, setToast] = useState(null);
  const [aiChatMessages, setAiChatMessages] = useState([
    { role: 'assistant', text: '¡Hola! Soy tu asistente de Inteligencia Artificial para Remodelaciones. Puedo ayudarte a analizar tus leads, redactar cotizaciones detalladas o estructurar mensajes de seguimiento para WhatsApp adaptados al mercado colombiano. ¿Qué hacemos hoy?' }
  ]);
  const [chatInput, setChatInput] = useState('');
  const [isSendingChat, setIsSendingChat] = useState(false);
  const [newLeadData, setNewLeadData] = useState({
    name: '', phone: '', email: '', city: 'Bogotá', neighborhood: '',
    projectType: '', budget: '', notes: '', stage: 'contacto_inicial'
  });

  const fileInputRef = useRef(null);

  // Cargar dinámicamente librerías para parseo de archivos en caliente
  useEffect(() => {
    // 1. Cargar SheetJS para Excel (.xlsx, .xls)
    if (!window.XLSX) {
      const xlsxScript = document.createElement('script');
      xlsxScript.src = "https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js";
      xlsxScript.async = true;
      xlsxScript.onload = () => setLoadedLibraries(prev => ({ ...prev, xlsx: true }));
      document.body.appendChild(xlsxScript);
    } else {
      setLoadedLibraries(prev => ({ ...prev, xlsx: true }));
    }

    // 2. Cargar PDF.js para documentos (.pdf)
    if (!window.pdfjsLib) {
      const pdfScript = document.createElement('script');
      pdfScript.src = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.4.120/pdf.min.js";
      pdfScript.async = true;
      pdfScript.onload = () => {
        window.pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.4.120/pdf.worker.min.js";
        setLoadedLibraries(prev => ({ ...prev, pdf: true }));
      };
      document.body.appendChild(pdfScript);
    } else {
      setLoadedLibraries(prev => ({ ...prev, pdf: true }));
    }
  }, []);

  // Guardar datos en localstorage simulando persistencia local simple
  useEffect(() => {
    localStorage.setItem('crm_remodelacion_leads', JSON.stringify(leads));
  }, [leads]);

  const showToast = (message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 4000);
  };

  // Helper para llamado con backoff exponencial al modelo Gemini
  async function callGemini(prompt, systemInstruction = "", formatJson = false) {
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
    const payload = {
      contents: [{ parts: [{ text: prompt }] }]
    };
    if (systemInstruction) {
      payload.systemInstruction = { parts: [{ text: systemInstruction }] };
    }
    if (formatJson) {
      payload.generationConfig = {
        responseMimeType: "application/json"
      };
    }

    let delay = 1000;
    for (let i = 0; i < 5; i++) {
      try {
        const response = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        if (response.ok) {
          const data = await response.json();
          return data.candidates?.[0]?.content?.parts?.[0]?.text || "";
        }
        if (response.status === 429 || response.status >= 500) {
          await new Promise(res => setTimeout(res, delay));
          delay *= 2;
        } else {
          throw new Error(`API Error: ${response.status}`);
        }
      } catch (error) {
        if (i === 4) throw error;
        await new Promise(res => setTimeout(res, delay));
        delay *= 2;
      }
    }
    throw new Error("Failed to reach Gemini after 5 retries.");
  }

  // Procesar archivo seleccionado (Excel, PDF, CSV, TXT)
  const handleFileUpload = async (event) => {
    const file = event.target.files[0];
    if (!file) return;

    setIsFileReading(true);
    const fileExtension = file.name.split('.').pop().toLowerCase();

    try {
      if (fileExtension === 'txt' || fileExtension === 'csv' || fileExtension === 'json') {
        const reader = new FileReader();
        reader.onload = (e) => {
          setParsingText(e.target.result);
          setIsFileReading(false);
          showToast(`Se cargó "${file.name}" con éxito. Revisa el texto extraído abajo y haz clic en extraer.`, "success");
        };
        reader.readAsText(file);
      } 
      else if (fileExtension === 'xlsx' || fileExtension === 'xls') {
        if (!window.XLSX) {
          throw new Error("La librería de procesamiento Excel aún se está cargando. Por favor, reintenta en unos segundos.");
        }
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const data = new Uint8Array(e.target.result);
            const workbook = window.XLSX.read(data, { type: 'array' });
            let extractedText = "";
            workbook.SheetNames.forEach(sheetName => {
              const worksheet = workbook.Sheets[sheetName];
              const csv = window.XLSX.utils.sheet_to_csv(worksheet);
              extractedText += `--- HOJA DE TRABAJO: ${sheetName} ---\n${csv}\n\n`;
            });
            setParsingText(extractedText);
            setIsFileReading(false);
            showToast(`Hojas de Excel leídas con éxito de "${file.name}".`, "success");
          } catch (err) {
            setIsFileReading(false);
            showToast("No pudimos leer la estructura del archivo Excel.", "error");
          }
        };
        reader.readAsArrayBuffer(file);
      } 
      else if (fileExtension === 'pdf') {
        if (!window.pdfjsLib) {
          throw new Error("La librería de procesamiento PDF aún se está cargando. Por favor, reintenta en unos segundos.");
        }
        const reader = new FileReader();
        reader.onload = async (e) => {
          try {
            const typedarray = new Uint8Array(e.target.result);
            const pdf = await window.pdfjsLib.getDocument({ data: typedarray }).promise;
            let extractedText = "";
            
            for (let i = 1; i <= pdf.numPages; i++) {
              const page = await pdf.getPage(i);
              const textContent = await page.getTextContent();
              const pageText = textContent.items.map(item => item.str).join(" ");
              extractedText += `--- PÁGINA DEL PDF ${i} ---\n${pageText}\n\n`;
            }
            
            setParsingText(extractedText);
            setIsFileReading(false);
            showToast(`Contenido de texto del PDF "${file.name}" extraído.`, "success");
          } catch (err) {
            console.error(err);
            setIsFileReading(false);
            showToast("Error al parsear el PDF internamente. Intenta copiar y pegar el texto.", "error");
          }
        };
        reader.readAsArrayBuffer(file);
      } 
      else {
        setIsFileReading(false);
        showToast("Tipo de archivo no soportado. Por favor utiliza PDF, Excel, CSV o TXT.", "error");
      }
    } catch (error) {
      setIsFileReading(false);
      showToast(error.message, "error");
    }
  };

  // Parsear texto de PDF/Excel usando IA
  const handleAIParse = async () => {
    if (!parsingText.trim()) {
      showToast("Por favor ingresa texto o carga un archivo primero.", "error");
      return;
    }
    setIsParsing(true);
    const systemInstruction = `Eres un experto transcriptor y analizador de datos de ventas de construcción y remodelación en Colombia. Tu trabajo es recibir un fragmento de texto desordenado (que puede venir de un PDF escaneado, una conversación de WhatsApp o una hoja de cálculo pegada en bruto) y estructurarlo en formato JSON que cumpla exactamente con la estructura requerida.
    Deberás calcular de forma lógica:
    1. Un "aiScore" de 0 a 100 basado en qué tan calificado está el lead (si tiene presupuesto, tiempo de inicio, alcance claro).
    2. Un "aiQualification" breve en español que resuma el análisis técnico de la remodelación.
    3. Moneda: Presupuesto en pesos colombianos (COP). Si no se indica, estima uno realista basado en el tipo de remodelación (Ej: Baño simple 8M-15M COP, Cocina 15M-40M COP, Todo el apto 50M-120M COP).
    4. Ciudades válidas principales de Colombia (Bogotá, Medellín, Cali, Barranquilla, Bucaramanga, Pereira, Cartagena, etc.).
    Retorna un objeto JSON con una propiedad "leads" que sea una lista de leads parseados.`;

    const prompt = `Analiza el siguiente texto y extrae todos los leads posibles de remodelación que encuentres. 
    Asegúrate de responder únicamente con el objeto JSON válido.
    Formato JSON esperado:
    {
      "leads": [
        {
          "name": "Nombre Completo",
          "phone": "Teléfono con código +57 si es posible",
          "email": "correo@dominio.com o vacío si no hay",
          "city": "Ciudad colombiana",
          "neighborhood": "Barrio si se menciona",
          "projectType": "Tipo de obra (ej: Remodelación Cocina, Obra blanca, etc)",
          "budget": numero_presupuesto_en_COP,
          "stage": "contacto_inicial",
          "notes": "Detalles adicionales, materiales deseados, áreas a intervenir",
          "aiScore": score_entre_10_y_100,
          "aiQualification": "Análisis rápido del perfil del cliente en español"
        }
      ]
    }

    Texto a procesar:
    ---
    ${parsingText}
    ---`;

    try {
      const resultText = await callGemini(prompt, systemInstruction, true);
      const parsed = JSON.parse(resultText);
      if (parsed && parsed.leads && Array.isArray(parsed.leads)) {
        const formattedLeads = parsed.leads.map(lead => ({
          ...lead,
          id: `lead-ai-${Date.now()}-${Math.random().toString(36).substr(2, 5)}`,
          createdAt: new Date().toISOString().split('T')[0]
        }));
        setLeads(prev => [...formattedLeads, ...prev]);
        showToast(`¡Se han importado con éxito ${formattedLeads.length} leads gracias a la IA!`);
        setParsingText('');
        setActiveTab('kanban');
      } else {
        throw new Error("Formato JSON de respuesta inesperado.");
      }
    } catch (error) {
      console.error(error);
      showToast("No pudimos procesar los datos de forma automática. Intenta con un formato más claro o ingresa un lead manualmente.", "error");
    } finally {
      setIsParsing(false);
    }
  };

  // Crear lead manual
  const handleCreateLead = () => {
    if (!newLeadData.name || !newLeadData.projectType) {
      showToast("Por favor completa el nombre y el tipo de proyecto.", "error");
      return;
    }
    const newLead = {
      ...newLeadData,
      id: `lead-manual-${Date.now()}`,
      budget: Number(newLeadData.budget) || 0,
      aiScore: 70, // Inicial por defecto
      aiQualification: "Lead ingresado manualmente. Pendiente de diagnóstico de diseño y viabilidad presupuestal.",
      createdAt: new Date().toISOString().split('T')[0]
    };
    setLeads(prev => [newLead, ...prev]);
    setIsNewLeadModalOpen(false);
    setNewLeadData({
      name: '', phone: '', email: '', city: 'Bogotá', neighborhood: '',
      projectType: '', budget: '', notes: '', stage: 'contacto_inicial'
    });
    showToast("Nuevo lead registrado con éxito.");
  };

  // Actualizar estado de lead en Kanban
  const updateLeadStage = (leadId, newStage) => {
    setLeads(prev => prev.map(lead => {
      if (lead.id === leadId) {
        return { ...lead, stage: newStage };
      }
      return lead;
    }));
    showToast("Fase del proyecto actualizada.");
  };

  // Eliminar un Lead
  const handleDeleteLead = (leadId) => {
    if (confirm("¿Estás seguro de que deseas eliminar este prospecto del CRM?")) {
      setLeads(prev => prev.filter(l => l.id !== leadId));
      setSelectedLead(null);
      showToast("Lead eliminado correctamente.", "error");
    }
  };

  // Enviar consulta al chat de IA corporativo (Gemini)
  const handleSendAiChat = async () => {
    if (!chatInput.trim()) return;
    const userMsg = { role: 'user', text: chatInput };
    setAiChatMessages(prev => [...prev, userMsg]);
    setChatInput('');
    setIsSendingChat(true);

    const systemInstruction = `Eres un asesor estratégico de negocios y remodelaciones en Colombia. Ayudas al dueño de una constructora de remodelación de interiores a tomar decisiones, cotizar proyectos, cerrar ventas y optimizar recursos de obras. Tienes acceso al conocimiento del mercado de acabados colombiano (Homecenter, Corona, Decorcerámica, etc.) y usas jerga profesional amable pero comercial ("obra blanca", "obra gris", "enchapes", "estrato", "porcelanato", etc.). Conoce que los leads actuales en el CRM son: ${JSON.stringify(leads)}. Responde de manera clara, estructurada y en un formato elegante.`;

    try {
      const response = await callGemini(chatInput, systemInstruction, false);
      setAiChatMessages(prev => [...prev, { role: 'assistant', text: response }]);
    } catch (error) {
      console.error(error);
      setAiChatMessages(prev => [...prev, { role: 'assistant', text: 'Lo siento, tuve un problema de conexión al procesar tu consulta. Por favor intenta de nuevo.' }]);
    } finally {
      setIsSendingChat(false);
    }
  };

  // Generar estrategia de ventas/remodelación hiperpersonalizada con IA para el Lead Seleccionado
  const generateLeadStrategy = async (lead) => {
    showToast("La IA está analizando los acabados y generando tu propuesta comercial...", "info");
    const prompt = `Genera una estrategia de ventas, un estimado de desglose de materiales de remodelación y un mensaje persuasivo para enviar por WhatsApp a este lead colombiano:
    Nombre: ${lead.name}
    Ciudad: ${lead.city} - Barrio: ${lead.neighborhood}
    Proyecto: ${lead.projectType}
    Presupuesto planteado: $${lead.budget.toLocaleString('es-CO')} COP
    Detalles: ${lead.notes}

    Por favor, incluye:
    1. DIAGNÓSTICO TÉCNICO: Análisis de viabilidad de los materiales y acabados según el presupuesto en Colombia.
    2. DESGLOSE SUGERIDO DE PRESUPUESTO: Cómo distribuir el dinero en Materiales, Mano de Obra y Utilidad.
    3. PLANTILLA WHATSAPP COMERCIAL: Mensaje cálido y profesional con modismos de Colombia (pero elegante) listo para copiar y enviar.`;

    try {
      const strategy = await callGemini(prompt, "Eres un director de proyectos de remodelación residencial premium en Colombia.", false);
      setLeads(prev => prev.map(l => {
        if (l.id === lead.id) {
          return { ...l, aiStrategy: strategy };
        }
        return l;
      }));
      // Actualizar el modal activo
      setSelectedLead(prev => ({ ...prev, aiStrategy: strategy }));
      showToast("¡Análisis y estrategia de IA generados con éxito!");
    } catch (error) {
      console.error(error);
      showToast("Error al conectar con la IA para generar la estrategia.", "error");
    }
  };

  // Filtrar Leads por búsqueda
  const filteredLeads = leads.filter(lead => 
    lead.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    lead.projectType.toLowerCase().includes(searchTerm.toLowerCase()) ||
    lead.city.toLowerCase().includes(searchTerm.toLowerCase())
  );

  // Totales para Dashboard
  const totalBudget = leads.reduce((acc, curr) => acc + curr.budget, 0);
  const averageScore = Math.round(leads.reduce((acc, curr) => acc + (curr.aiScore || 0), 0) / (leads.length || 1));
  const leadsByStage = Object.keys(STAGES).reduce((acc, stage) => {
    acc[stage] = leads.filter(l => l.stage === stage).length;
    return acc;
  }, {});

  return (
    <div className="min-h-screen bg-slate-900 text-slate-100 flex flex-col font-sans">
      {/* Toast Notification */}
      {toast && (
        <div className={`fixed bottom-5 right-5 z-50 flex items-center gap-2 px-4 py-3 rounded-xl shadow-2xl transition-all border ${
          toast.type === 'error' ? 'bg-red-950/95 text-red-300 border-red-800' : 
          toast.type === 'info' ? 'bg-amber-950/95 text-amber-300 border-amber-800' : 
          'bg-emerald-950/95 text-emerald-300 border-emerald-800'
        }`}>
          {toast.type === 'error' ? <AlertCircle className="w-5 h-5 text-red-400" /> : <Sparkles className="w-5 h-5 text-amber-400" />}
          <span className="text-sm font-medium">{toast.message}</span>
        </div>
      )}

      {/* Header Principal */}
      <header className="border-b border-slate-800 bg-slate-950 px-6 py-4 flex flex-col md:flex-row justify-between items-center gap-4">
        <div className="flex items-center gap-3">
          <div className="bg-gradient-to-tr from-amber-500 to-orange-600 p-2.5 rounded-xl text-white shadow-lg shadow-amber-500/10">
            <Building className="w-6 h-6" />
          </div>
          <div>
            <h1 className="text-xl font-bold tracking-wide flex items-center gap-2">
              ObraInteligent <span className="bg-gradient-to-r from-amber-400 to-orange-500 text-slate-950 text-[10px] uppercase font-black px-2 py-0.5 rounded-full">AI CRM</span>
            </h1>
            <p className="text-xs text-slate-400">Automatización y gestión de leads para remodelaciones en Colombia</p>
          </div>
        </div>

        {/* Búsqueda y Acción rápida */}
        <div className="flex items-center gap-3 w-full md:w-auto">
          <div className="relative flex-1 md:w-64">
            <Search className="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" />
            <input 
              type="text" 
              placeholder="Buscar cliente, obra, ciudad..." 
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="w-full bg-slate-900 border border-slate-700 rounded-xl py-2 pl-9 pr-4 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500 text-slate-200 placeholder-slate-500"
            />
          </div>
          <button 
            onClick={() => setIsNewLeadModalOpen(true)}
            className="bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-4 py-2 rounded-xl text-sm flex items-center gap-2 transition duration-200 shadow-md shadow-amber-500/15"
          >
            <Plus className="w-4 h-4 stroke-[3px]" /> Nuevo Lead
          </button>
        </div>
      </header>

      {/* Barra de Navegación Lateral / Tabs */}
      <div className="flex flex-1 overflow-hidden">
        <nav className="hidden lg:flex flex-col w-64 bg-slate-950 border-r border-slate-800 p-4 gap-1">
          <p className="text-[10px] font-semibold text-slate-500 uppercase tracking-widest px-3 mb-2">Secciones</p>
          <button 
            onClick={() => setActiveTab('dashboard')}
            className={`flex items-center gap-3 px-3 py-3 rounded-xl text-sm font-medium transition ${
              activeTab === 'dashboard' ? 'bg-amber-500/10 text-amber-400' : 'text-slate-400 hover:bg-slate-900 hover:text-slate-200'
            }`}
          >
            <TrendingUp className="w-4 h-4" /> Dashboard de Ventas
          </button>
          <button 
            onClick={() => setActiveTab('kanban')}
            className={`flex items-center gap-3 px-3 py-3 rounded-xl text-sm font-medium transition ${
              activeTab === 'kanban' ? 'bg-amber-500/10 text-amber-400' : 'text-slate-400 hover:bg-slate-900 hover:text-slate-200'
            }`}
          >
            <Layers className="w-4 h-4" /> Tablero de Obras
          </button>
          <button 
            onClick={() => setActiveTab('parser')}
            className={`flex items-center gap-3 px-3 py-3 rounded-xl text-sm font-medium transition ${
              activeTab === 'parser' ? 'bg-amber-500/10 text-amber-400' : 'text-slate-400 hover:bg-slate-900 hover:text-slate-200'
            }`}
          >
            <Upload className="w-4 h-4" /> Alimentar CRM (PDF/Excel)
          </button>
          <button 
            onClick={() => setActiveTab('aichat')}
            className={`flex items-center gap-3 px-3 py-3 rounded-xl text-sm font-medium transition ${
              activeTab === 'aichat' ? 'bg-amber-500/10 text-amber-400' : 'text-slate-400 hover:bg-slate-900 hover:text-slate-200'
            }`}
          >
            <Bot className="w-4 h-4" /> Consultor IA Remodelación
          </button>

          <div className="mt-auto border-t border-slate-800 pt-4">
            <div className="bg-slate-900/60 p-3 rounded-xl border border-slate-800">
              <div className="flex items-center gap-2 mb-1">
                <Sparkles className="w-4 h-4 text-amber-400" />
                <span className="text-xs font-semibold text-slate-200">Motor Inteligente</span>
              </div>
              <p className="text-[11px] text-slate-500 leading-relaxed">
                Potenciado con Gemini 2.5 Flash para optimizar cotizaciones de obras en Colombia.
              </p>
            </div>
          </div>
        </nav>

        {/* Mobile Navigation Bar */}
        <div className="lg:hidden fixed bottom-0 left-0 right-0 bg-slate-950 border-t border-slate-800 z-40 flex justify-around p-2">
          <button 
            onClick={() => setActiveTab('dashboard')}
            className={`flex flex-col items-center p-2 text-xs gap-1 ${activeTab === 'dashboard' ? 'text-amber-400' : 'text-slate-500'}`}
          >
            <TrendingUp className="w-5 h-5" />
            <span>Métricas</span>
          </button>
          <button 
            onClick={() => setActiveTab('kanban')}
            className={`flex flex-col items-center p-2 text-xs gap-1 ${activeTab === 'kanban' ? 'text-amber-400' : 'text-slate-500'}`}
          >
            <Layers className="w-5 h-5" />
            <span>Obras</span>
          </button>
          <button 
            onClick={() => setActiveTab('parser')}
            className={`flex flex-col items-center p-2 text-xs gap-1 ${activeTab === 'parser' ? 'text-amber-400' : 'text-slate-500'}`}
          >
            <Upload className="w-5 h-5" />
            <span>Importar</span>
          </button>
          <button 
            onClick={() => setActiveTab('aichat')}
            className={`flex flex-col items-center p-2 text-xs gap-1 ${activeTab === 'aichat' ? 'text-amber-400' : 'text-slate-500'}`}
          >
            <Bot className="w-5 h-5" />
            <span>IA Chat</span>
          </button>
        </div>

        {/* Panel de Contenido Principal */}
        <main className="flex-1 overflow-y-auto p-4 md:p-6 pb-20 lg:pb-6 bg-slate-900">
          
          {/* TAB: DASHBOARD */}
          {activeTab === 'dashboard' && (
            <div className="space-y-6">
              <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-3">
                <div>
                  <h2 className="text-2xl font-bold tracking-tight">Panel de Control de Remodelaciones</h2>
                  <p className="text-sm text-slate-400">Resumen comercial de cotizaciones y obras activas en pesos colombianos.</p>
                </div>
                <div className="bg-slate-800/50 px-3 py-1.5 rounded-lg border border-slate-700 text-xs text-slate-400 flex items-center gap-2">
                  <span className="w-2.5 h-2.5 bg-emerald-500 rounded-full animate-pulse"></span>
                  Datos del Mercado Local Activos
                </div>
              </div>

              {/* Tarjetas de Métricas Rápidas */}
              <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800 relative overflow-hidden group hover:border-amber-500/30 transition">
                  <div className="absolute top-0 right-0 p-4 opacity-10 text-amber-500 group-hover:scale-110 transition">
                    <Briefcase className="w-16 h-16" />
                  </div>
                  <p className="text-xs font-semibold text-slate-500 uppercase tracking-wider">Leads en Pipeline</p>
                  <p className="text-3xl font-extrabold mt-2 text-slate-100">{leads.length}</p>
                  <p className="text-xs text-emerald-400 mt-2 flex items-center gap-1">
                    <TrendingUp className="w-3.5 h-3.5" /> +15% esta semana
                  </p>
                </div>

                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800 relative overflow-hidden group hover:border-amber-500/30 transition">
                  <div className="absolute top-0 right-0 p-4 opacity-10 text-amber-500 group-hover:scale-110 transition">
                    <DollarSign className="w-16 h-16" />
                  </div>
                  <p className="text-xs font-semibold text-slate-500 uppercase tracking-wider">Volumen Cotizado</p>
                  <p className="text-2xl font-extrabold mt-2 text-amber-400">
                    ${totalBudget.toLocaleString('es-CO')} <span className="text-xs text-slate-500 font-bold">COP</span>
                  </p>
                  <p className="text-xs text-slate-400 mt-2">Remodelaciones residenciales / comerciales</p>
                </div>

                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800 relative overflow-hidden group hover:border-emerald-500/30 transition">
                  <div className="absolute top-0 right-0 p-4 opacity-10 text-emerald-500 group-hover:scale-110 transition">
                    <Sparkles className="w-16 h-16" />
                  </div>
                  <p className="text-xs font-semibold text-slate-500 uppercase tracking-wider">Calificación IA Promedio</p>
                  <p className="text-3xl font-extrabold mt-2 text-slate-100">{averageScore}<span className="text-sm text-slate-500">/100</span></p>
                  <p className="text-xs text-amber-400 mt-2 flex items-center gap-1">
                    <CheckCircle2 className="w-3.5 h-3.5" /> Leads altamente viables
                  </p>
                </div>

                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800 relative overflow-hidden group hover:border-orange-500/30 transition">
                  <div className="absolute top-0 right-0 p-4 opacity-10 text-orange-500 group-hover:scale-110 transition">
                    <Building className="w-16 h-16" />
                  </div>
                  <p className="text-xs font-semibold text-slate-500 uppercase tracking-wider">Obras en Ejecución</p>
                  <p className="text-3xl font-extrabold mt-2 text-slate-100">
                    {leads.filter(l => l.stage === 'obra_ejecucion').length}
                  </p>
                  <p className="text-xs text-slate-400 mt-2">Proyectos activos en sitio</p>
                </div>
              </div>

              {/* Gráficos / Distribución de Embudo de Ventas */}
              <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
                
                {/* Distribución por Etapa */}
                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800 lg:col-span-2">
                  <h3 className="text-sm font-bold uppercase tracking-wider text-slate-400 mb-4 flex items-center gap-2">
                    <Layers className="w-4 h-4 text-amber-500" /> Estado del Embudo de Remodelaciones
                  </h3>
                  <div className="space-y-4">
                    {Object.keys(STAGES).map(stageKey => {
                      const count = leadsByStage[stageKey] || 0;
                      const percentage = leads.length ? (count / leads.length) * 100 : 0;
                      return (
                        <div key={stageKey}>
                          <div className="flex justify-between text-xs font-medium mb-1">
                            <span className="text-slate-300">{STAGES[stageKey].label}</span>
                            <span className="text-slate-400">{count} {count === 1 ? 'prospecto' : 'prospectos'} ({Math.round(percentage)}%)</span>
                          </div>
                          <div className="w-full h-3 bg-slate-900 rounded-full overflow-hidden border border-slate-800">
                            <div 
                              className="h-full bg-gradient-to-r from-amber-500 to-orange-500 rounded-full transition-all duration-500"
                              style={{ width: `${percentage}%` }}
                            ></div>
                          </div>
                        </div>
                      );
                    })}
                  </div>
                </div>

                {/* Ciudades y Localización */}
                <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800">
                  <h3 className="text-sm font-bold uppercase tracking-wider text-slate-400 mb-4 flex items-center gap-2">
                    <MapPin className="w-4 h-4 text-orange-500" /> Presencia en Ciudades (Leads)
                  </h3>
                  <div className="space-y-3">
                    {['Bogotá', 'Medellín', 'Cali', 'Barranquilla'].map(city => {
                      const count = leads.filter(l => l.city.toLowerCase() === city.toLowerCase()).length;
                      return (
                        <div key={city} className="flex justify-between items-center p-2.5 rounded-xl bg-slate-900/50 border border-slate-800">
                          <span className="text-sm text-slate-200 font-medium">{city}</span>
                          <span className="bg-slate-800 text-amber-400 font-bold px-2.5 py-1 rounded-lg text-xs">
                            {count} Proy.
                          </span>
                        </div>
                      );
                    })}
                  </div>
                </div>

              </div>

              {/* Leads Destacados por Inteligencia Artificial */}
              <div className="bg-slate-950 p-5 rounded-2xl border border-slate-800">
                <div className="flex justify-between items-center mb-4">
                  <h3 className="text-sm font-bold uppercase tracking-wider text-slate-400 flex items-center gap-2">
                    <Sparkles className="w-4 h-4 text-amber-500 animate-pulse" /> Recomendación de Cierre (IA Inteligente)
                  </h3>
                  <span className="text-xs text-slate-500">Leads con mejor calificación técnica de presupuesto</span>
                </div>
                
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  {leads.filter(l => l.aiScore >= 80).slice(0, 4).map(lead => (
                    <div 
                      key={lead.id}
                      onClick={() => setSelectedLead(lead)}
                      className="p-4 rounded-xl bg-slate-900 hover:bg-slate-850 border border-slate-800 hover:border-slate-700 transition cursor-pointer flex flex-col justify-between"
                    >
                      <div>
                        <div className="flex justify-between items-start mb-2">
                          <div>
                            <h4 className="font-semibold text-slate-200 text-sm">{lead.name}</h4>
                            <p className="text-xs text-slate-400">{lead.projectType}</p>
                          </div>
                          <span className="bg-emerald-500/10 text-emerald-400 text-xs font-bold px-2.5 py-1 rounded-lg flex items-center gap-1">
                            {lead.aiScore}% Viabilidad
                          </span>
                        </div>
                        <p className="text-xs text-slate-500 italic mt-2 line-clamp-2">
                          "{lead.aiQualification}"
                        </p>
                      </div>
                      <div className="border-t border-slate-800/80 mt-3 pt-3 flex justify-between items-center text-xs">
                        <span className="text-slate-400 flex items-center gap-1">
                          <MapPin className="w-3 h-3 text-red-400" /> {lead.city} ({lead.neighborhood || 'Sector general'})
                        </span>
                        <span className="text-amber-400 font-semibold">
                          ${lead.budget.toLocaleString('es-CO')} COP
                        </span>
                      </div>
                    </div>
                  ))}
                </div>
              </div>

            </div>
          )}

          {/* TAB: KANBAN BOARD */}
          {activeTab === 'kanban' && (
            <div className="space-y-6">
              <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
                <div>
                  <h2 className="text-2xl font-bold tracking-tight">Tablero de Control de Remodelaciones (Kanban)</h2>
                  <p className="text-sm text-slate-400">Controla el ciclo de vida desde el diseño inicial hasta la entrega final de la obra.</p>
                </div>
                <div className="flex gap-2">
                  <button 
                    onClick={() => {
                      setLeads(INITIAL_LEADS);
                      showToast("Se han restablecido los datos demo del mercado colombiano.");
                    }}
                    className="bg-slate-800 hover:bg-slate-700 text-slate-300 px-3 py-1.5 rounded-xl text-xs flex items-center gap-1.5 transition"
                  >
                    <RefreshCw className="w-3.5 h-3.5" /> Recargar Demo
                  </button>
                </div>
              </div>

              {/* Columnas Kanban */}
              <div className="grid grid-cols-1 md:grid-cols-5 gap-4 overflow-x-auto pb-4">
                {Object.keys(STAGES).map(stageKey => {
                  const stageLeads = filteredLeads.filter(l => l.stage === stageKey);
                  return (
                    <div key={stageKey} className="bg-slate-950 p-3 rounded-2xl border border-slate-800 flex flex-col min-w-[250px] max-h-[70vh]">
                      {/* Cabecera Columna */}
                      <div className="flex justify-between items-center mb-4 pb-2 border-b border-slate-900">
                        <span className="font-semibold text-xs tracking-wide text-slate-300 flex items-center gap-1.5">
                          <span className="w-2 h-2 rounded-full bg-amber-500"></span>
                          {STAGES[stageKey].label}
                        </span>
                        <span className="bg-slate-900 text-slate-400 px-2 py-0.5 rounded-full text-[10px] font-bold">
                          {stageLeads.length}
                        </span>
                      </div>

                      {/* Lista de Tarjetas */}
                      <div className="flex-1 overflow-y-auto space-y-3 pr-1">
                        {stageLeads.length === 0 ? (
                          <div className="text-center py-8 text-slate-600 border border-dashed border-slate-900 rounded-xl">
                            <p className="text-xs">Sin proyectos aquí</p>
                          </div>
                        ) : (
                          stageLeads.map(lead => (
                            <div 
                              key={lead.id}
                              onClick={() => setSelectedLead(lead)}
                              className="p-3.5 rounded-xl bg-slate-900 border border-slate-800/80 hover:border-slate-700/80 cursor-pointer transition hover:-translate-y-0.5"
                            >
                              <div className="flex justify-between items-start mb-2">
                                <h4 className="font-bold text-slate-200 text-xs line-clamp-1">{lead.name}</h4>
                                <span className={`text-[9px] font-extrabold px-1.5 py-0.5 rounded ${
                                  lead.aiScore >= 80 ? 'bg-emerald-950 text-emerald-400 border border-emerald-900' :
                                  lead.aiScore >= 60 ? 'bg-amber-950 text-amber-400 border border-amber-900' :
                                  'bg-red-950 text-red-400 border border-red-900'
                                }`}>
                                  {lead.aiScore}% IA
                                </span>
                              </div>
                              
                              <p className="text-[11px] text-slate-400 font-medium line-clamp-2">{lead.projectType}</p>
                              
                              <div className="flex justify-between items-center mt-3 pt-3 border-t border-slate-800/60 text-[10px]">
                                <span className="text-slate-500 flex items-center gap-0.5">
                                  <MapPin className="w-2.5 h-2.5" /> {lead.city}
                                </span>
                                <span className="text-amber-400 font-bold">
                                  ${lead.budget ? (lead.budget / 1000000).toFixed(1) + 'M' : '0'} COP
                                </span>
                              </div>

                              {/* Selector rápido de fase para facilitar navegación */}
                              <div className="mt-3 flex gap-1 justify-end">
                                {Object.keys(STAGES).slice(0, 5).map((nextStage) => {
                                  if (nextStage === lead.stage) return null;
                                  return (
                                    <button
                                      key={nextStage}
                                      title={`Mover a ${STAGES[nextStage].label}`}
                                      onClick={(e) => {
                                        e.stopPropagation();
                                        updateLeadStage(lead.id, nextStage);
                                      }}
                                      className="p-1 rounded bg-slate-800 hover:bg-slate-700 text-[9px] text-slate-400 hover:text-white transition"
                                    >
                                      ➔
                                    </button>
                                  );
                                })}
                              </div>

                            </div>
                          ))
                        )}
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>
          )}

          {/* TAB: LEAD PARSER (ALIMENTAR CRM CON PDF O HOJA DE CÁLCULO) */}
          {activeTab === 'parser' && (
            <div className="max-w-4xl mx-auto space-y-6">
              <div>
                <h2 className="text-2xl font-bold tracking-tight">Alimentar CRM Inteligente (Carga Masiva)</h2>
                <p className="text-sm text-slate-400">
                  Arrastra, selecciona un archivo o pega el texto directamente de documentos PDF, Excel (.xlsx, .xls), CSV o TXT. Nuestra IA extraerá automáticamente la información de los leads y la estructurará al instante.
                </p>
              </div>

              {/* Zona de Subida e Importación de Archivos */}
              <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                {/* Lector de Archivos */}
                <div 
                  onClick={() => fileInputRef.current && fileInputRef.current.click()}
                  className="bg-slate-950 p-6 rounded-2xl border border-dashed border-slate-700 hover:border-amber-500 hover:bg-slate-900/40 transition cursor-pointer flex flex-col items-center justify-center text-center group h-64"
                >
                  <input 
                    type="file" 
                    ref={fileInputRef}
                    onChange={handleFileUpload}
                    className="hidden" 
                    accept=".pdf,.xlsx,.xls,.csv,.txt,.json"
                  />
                  
                  {isFileReading ? (
                    <div className="space-y-3">
                      <RefreshCw className="w-12 h-12 text-amber-500 animate-spin mx-auto" />
                      <p className="text-sm text-slate-300 font-semibold">Extrayendo texto del archivo...</p>
                      <p className="text-xs text-slate-500">Esto tomará sólo un segundo</p>
                    </div>
                  ) : (
                    <div className="space-y-4">
                      <div className="bg-slate-900 p-4 rounded-full inline-block group-hover:scale-110 transition border border-slate-800">
                        <Upload className="w-10 h-10 text-amber-400" />
                      </div>
                      <div>
                        <p className="text-sm font-bold text-slate-200">Presiona aquí para subir un archivo</p>
                        <p className="text-xs text-slate-400 mt-1">Soporta formatos PDF, Excel, CSV y Texto (.txt)</p>
                      </div>
                      <div className="flex gap-2 justify-center pt-2">
                        <span className={`px-2 py-0.5 text-[9px] font-bold rounded ${loadedLibraries.pdf ? 'bg-emerald-950 text-emerald-400' : 'bg-slate-800 text-slate-500'}`}>
                          PDF Reader {loadedLibraries.pdf ? 'Activo' : 'Cargando'}
                        </span>
                        <span className={`px-2 py-0.5 text-[9px] font-bold rounded ${loadedLibraries.xlsx ? 'bg-emerald-950 text-emerald-400' : 'bg-slate-800 text-slate-500'}`}>
                          Excel Reader {loadedLibraries.xlsx ? 'Activo' : 'Cargando'}
                        </span>
                      </div>
                    </div>
                  )}
                </div>

                {/* Explicación / Estado de Carga */}
                <div className="bg-slate-950/50 p-6 rounded-2xl border border-slate-800 flex flex-col justify-between h-64">
                  <div>
                    <h3 className="text-sm font-bold text-slate-300 flex items-center gap-2 mb-3">
                      <Sparkles className="w-4 h-4 text-amber-400" /> Automatización Integrada
                    </h3>
                    <p className="text-xs text-slate-400 leading-relaxed space-y-2">
                      <span>• <b>Hojas de Cálculo:</b> Se leerán todas las filas y columnas estructurándolas para la IA.</span><br/>
                      <span>• <b>PDFs:</b> Se extraerá de forma secuencial todo el texto en páginas internas sin perder cotizaciones.</span><br/>
                      <span>• <b>Procesamiento Local:</b> La decodificación del archivo es 100% segura y privada en tu navegador.</span>
                    </p>
                  </div>

                  <div className="bg-slate-900/80 p-3 rounded-xl border border-slate-800/80 flex items-center gap-2.5 text-xs text-slate-400">
                    <FileText className="w-4 h-4 text-blue-400 flex-shrink-0" />
                    <span>Una vez cargado, puedes refinar la información en el área de edición de la derecha.</span>
                  </div>
                </div>
              </div>

              {/* Área de Texto Extraído & Ejecución de IA */}
              <div className="bg-slate-950 p-6 rounded-2xl border border-slate-800 space-y-4">
                <div className="flex justify-between items-center pb-2 border-b border-slate-850">
                  <div className="flex items-center gap-2">
                    <FileSpreadsheet className="w-5 h-5 text-amber-400" />
                    <span className="font-semibold text-sm">Texto Extraído del Documento / Portapapeles</span>
                  </div>
                  {parsingText.length > 0 && (
                    <button 
                      onClick={() => setParsingText("")}
                      className="text-xs text-red-400 hover:text-red-300 transition flex items-center gap-1"
                    >
                      <X className="w-3.5 h-3.5" /> Limpiar texto
                    </button>
                  )}
                </div>

                <textarea
                  className="w-full h-60 bg-slate-900 border border-slate-700 rounded-xl p-4 text-sm font-mono text-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500"
                  placeholder="Aquí aparecerá automáticamente el contenido de texto de tus archivos cargados arriba. También puedes escribir o pegar texto directamente si lo deseas."
                  value={parsingText}
                  onChange={(e) => setParsingText(e.target.value)}
                />

                <div className="flex justify-between items-center pt-2">
                  <div className="text-xs text-slate-400 flex items-center gap-2">
                    <Sparkles className="w-4 h-4 text-amber-500" />
                    La IA analizará, estimará el presupuesto en COP y agregará los Leads al tablero.
                  </div>
                  <button
                    onClick={handleAIParse}
                    disabled={isParsing || !parsingText.trim()}
                    className="bg-amber-500 hover:bg-amber-600 disabled:bg-slate-800 text-slate-950 disabled:text-slate-500 font-bold px-6 py-2.5 rounded-xl text-sm flex items-center gap-2 transition shadow-md shadow-amber-500/10"
                  >
                    {isParsing ? (
                      <>
                        <RefreshCw className="w-4 h-4 animate-spin" /> Procesando con IA...
                      </>
                    ) : (
                      <>
                        <Bot className="w-4 h-4" /> Ejecutar Extractor de Leads
                      </>
                    )}
                  </button>
                </div>
              </div>

              {/* Plantilla de Ejemplo para Testeo */}
              <div className="bg-slate-950/60 p-5 rounded-xl border border-slate-800/80">
                <h4 className="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">¿No tienes archivos a la mano? Prueba con este ejemplo:</h4>
                <div className="bg-slate-900 p-3 rounded-lg text-xs font-mono text-slate-400 border border-slate-850">
                  {`Juliana Restrepo - Cel: +57 321 445 6678 - Correo: julirest@gmail.com - Medellín Laureles.
Quiere remodelar su cocina integral para tener espacio abierto hacia el comedor. Cuenta con un presupuesto de 28 millones de pesos COP. Quiere empezar a finales del próximo mes.

Andrés Felipe Beltrán en Cali (Pance), celular 300 111 2233. Remodelación total de terraza con jacuzzi. Quiere algo premium, piedra de cantera y deck de madera teca. Presupuesto aproximado: $45,000,000 COP.`}
                </div>
                <button
                  onClick={() => setParsingText(`Juliana Restrepo - Cel: +57 321 445 6678 - Correo: julirest@gmail.com - Medellín Laureles.
Quiere remodelar su cocina integral para tener espacio abierto hacia el comedor. Cuenta con un presupuesto de 28 millones de pesos COP. Quiere empezar a finales del próximo mes.

Andrés Felipe Beltrán en Cali (Pance), celular 300 111 2233. Remodelación total de terraza con jacuzzi. Quiere algo premium, piedra de cantera y deck de madera teca. Presupuesto aproximado: $45,000,000 COP.`)}
                  className="mt-3 text-xs text-amber-500 hover:text-amber-400 underline font-medium"
                >
                  Usar este ejemplo para probar
                </button>
              </div>
            </div>
          )}

          {/* TAB: CONSULTOR IA CHAT */}
          {activeTab === 'aichat' && (
            <div className="max-w-4xl mx-auto h-[78vh] flex flex-col bg-slate-950 rounded-2xl border border-slate-800 overflow-hidden">
              {/* Header Chat */}
              <div className="p-4 border-b border-slate-850 bg-slate-950/80 flex items-center justify-between">
                <div className="flex items-center gap-3">
                  <div className="bg-amber-500/10 p-2 rounded-xl text-amber-400">
                    <Bot className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="font-bold text-sm">Consultor de Ventas y Remodelación</h3>
                    <p className="text-xs text-slate-500">Pregúntale sobre tus leads, costos de materiales en Colombia o cotizaciones.</p>
                  </div>
                </div>
                <span className="text-[10px] bg-emerald-950 text-emerald-400 font-extrabold px-2 py-0.5 rounded border border-emerald-900 uppercase">
                  Conectado a Gemini 2.5
                </span>
              </div>

              {/* Mensajes */}
              <div className="flex-1 p-4 overflow-y-auto space-y-4 bg-slate-900/40">
                {aiChatMessages.map((msg, index) => (
                  <div key={index} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
                    <div className={`max-w-[80%] rounded-2xl p-4 text-sm ${
                      msg.role === 'user' 
                        ? 'bg-amber-500 text-slate-950 font-medium' 
                        : 'bg-slate-900 text-slate-300 border border-slate-800'
                    }`}>
                      <p className="whitespace-pre-line leading-relaxed">{msg.text}</p>
                    </div>
                  </div>
                ))}
                {isSendingChat && (
                  <div className="flex justify-start">
                    <div className="bg-slate-900 text-slate-400 border border-slate-800 rounded-2xl p-4 text-sm flex items-center gap-2">
                      <RefreshCw className="w-4 h-4 animate-spin text-amber-500" />
                      Redactando respuesta analítica para el mercado local...
                    </div>
                  </div>
                )}
              </div>

              {/* Input Chat */}
              <div className="p-3 border-t border-slate-850 bg-slate-950 flex gap-2">
                <input
                  type="text"
                  placeholder="Ej: ¿Qué estrategia comercial me recomiendas para el lead Carlos Mario Gómez?"
                  value={chatInput}
                  onChange={(e) => setChatInput(e.target.value)}
                  onKeyDown={(e) => e.key === 'Enter' && handleSendAiChat()}
                  className="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-4 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500"
                />
                <button
                  onClick={handleSendAiChat}
                  disabled={isSendingChat}
                  className="bg-amber-500 hover:bg-amber-600 disabled:bg-slate-800 text-slate-950 p-2.5 rounded-xl transition flex items-center justify-center"
                >
                  <Send className="w-4 h-4" />
                </button>
              </div>
            </div>
          )}

        </main>
      </div>

      {/* MODAL: DETALLES DE LEAD Y ASISTENCIA DE IA */}
      {selectedLead && (
        <div className="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center p-4">
          <div className="bg-slate-900 border border-slate-800 rounded-2xl w-full max-w-4xl max-h-[90vh] overflow-y-auto shadow-2xl">
            {/* Header Modal */}
            <div className="p-6 border-b border-slate-800 flex justify-between items-start bg-slate-950">
              <div>
                <div className="flex items-center gap-2 mb-1">
                  <span className={`text-xs font-bold px-2.5 py-1 rounded-full border ${STAGES[selectedLead.stage]?.color}`}>
                    {STAGES[selectedLead.stage]?.label}
                  </span>
                  <span className="text-xs bg-slate-850 text-slate-400 font-bold px-2 py-1 rounded">
                    Creado: {selectedLead.createdAt}
                  </span>
                </div>
                <h3 className="text-2xl font-bold text-slate-100">{selectedLead.name}</h3>
                <p className="text-sm text-amber-400 font-medium">{selectedLead.projectType}</p>
              </div>
              <button 
                onClick={() => setSelectedLead(null)}
                className="bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white p-1.5 rounded-lg transition"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            {/* Cuerpo del Modal */}
            <div className="p-6 grid grid-cols-1 md:grid-cols-3 gap-6">
              
              {/* Columna Izquierda: Información Básica del Lead */}
              <div className="space-y-5 md:border-r md:border-slate-800 md:pr-6">
                <div>
                  <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Contacto</h4>
                  <div className="space-y-2.5 text-sm">
                    <div className="flex items-center gap-2 text-slate-300">
                      <Phone className="w-4 h-4 text-slate-500" />
                      <span>{selectedLead.phone || 'Sin número'}</span>
                    </div>
                    <div className="flex items-center gap-2 text-slate-300">
                      <Mail className="w-4 h-4 text-slate-500" />
                      <span className="truncate">{selectedLead.email || 'Sin correo'}</span>
                    </div>
                    <div className="flex items-center gap-2 text-slate-300">
                      <MapPin className="w-4 h-4 text-slate-500" />
                      <span>{selectedLead.city} - {selectedLead.neighborhood || 'General'}</span>
                    </div>
                  </div>
                </div>

                <div>
                  <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Presupuesto Definido</h4>
                  <p className="text-xl font-extrabold text-amber-400">
                    ${selectedLead.budget?.toLocaleString('es-CO')} <span className="text-xs text-slate-500">COP</span>
                  </p>
                </div>

                <div>
                  <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2">Notas del Proyecto</h4>
                  <p className="text-xs text-slate-300 bg-slate-950 p-3 rounded-xl border border-slate-850 leading-relaxed max-h-48 overflow-y-auto">
                    {selectedLead.notes || 'Sin anotaciones de obra.'}
                  </p>
                </div>

                <div>
                  <h4 className="text-xs font-bold text-slate-500 uppercase tracking-wider mb-2 flex items-center gap-1.5">
                    <Bot className="w-3.5 h-3.5 text-amber-400" /> Calificación Inteligente
                  </h4>
                  <div className="bg-slate-950 p-3 rounded-xl border border-slate-850 space-y-2">
                    <div className="flex justify-between items-center">
                      <span className="text-xs text-slate-400">Puntaje IA</span>
                      <span className="text-xs font-extrabold text-emerald-400">{selectedLead.aiScore}%</span>
                    </div>
                    <p className="text-[11px] text-slate-400 leading-relaxed italic">
                      "{selectedLead.aiQualification}"
                    </p>
                  </div>
                </div>

                <div className="pt-4 border-t border-slate-850 flex justify-between gap-2">
                  <button 
                    onClick={() => handleDeleteLead(selectedLead.id)}
                    className="flex-1 bg-red-950 hover:bg-red-900 border border-red-900 text-red-300 px-3 py-2 rounded-xl text-xs font-medium transition flex items-center justify-center gap-1"
                  >
                    <Trash2 className="w-3.5 h-3.5" /> Eliminar Lead
                  </button>
                </div>
              </div>

              {/* Columna Derecha: Automatizaciones de IA y Mensajería */}
              <div className="md:col-span-2 space-y-5">
                <div className="flex justify-between items-center pb-2 border-b border-slate-850">
                  <h4 className="text-xs font-extrabold text-slate-400 uppercase tracking-wider flex items-center gap-1.5">
                    <Sparkles className="w-4 h-4 text-amber-400" /> Estrategia de Cierre & Diseño Sugerido por IA
                  </h4>
                  <button
                    onClick={() => generateLeadStrategy(selectedLead)}
                    className="bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold px-3 py-1.5 rounded-xl flex items-center gap-1 transition shadow-sm"
                  >
                    <RefreshCw className="w-3 h-3" /> Generar Estrategia con IA
                  </button>
                </div>

                {selectedLead.aiStrategy ? (
                  <div className="bg-slate-950 p-4 rounded-xl border border-slate-850 space-y-4 max-h-[55vh] overflow-y-auto">
                    <div className="text-xs text-slate-300 leading-relaxed whitespace-pre-line prose prose-invert font-sans">
                      {selectedLead.aiStrategy}
                    </div>
                  </div>
                ) : (
                  <div className="text-center py-16 bg-slate-950 rounded-xl border border-dashed border-slate-800 space-y-3">
                    <Bot className="w-12 h-12 text-slate-600 mx-auto" />
                    <p className="text-xs text-slate-400 max-w-sm mx-auto leading-relaxed">
                      ¿Quieres un análisis técnico de materiales, recomendación de presupuesto y propuesta comercial de WhatsApp con modismos locales?
                    </p>
                    <button
                      onClick={() => generateLeadStrategy(selectedLead)}
                      className="bg-amber-500/10 hover:bg-amber-500/20 text-amber-400 border border-amber-800/80 text-xs font-bold px-4 py-2 rounded-xl transition inline-flex items-center gap-1.5"
                    >
                      <Sparkles className="w-3.5 h-3.5" /> Analizar con IA ahora
                    </button>
                  </div>
                )}
              </div>

            </div>
          </div>
        </div>
      )}

      {/* MODAL: REGISTRO DE NUEVO LEAD MANUAL */}
      {isNewLeadModalOpen && (
        <div className="fixed inset-0 bg-slate-950/80 backdrop-blur-sm z-50 flex items-center justify-center p-4">
          <div className="bg-slate-900 border border-slate-800 rounded-2xl w-full max-w-lg shadow-2xl overflow-hidden">
            <div className="p-5 border-b border-slate-800 bg-slate-950 flex justify-between items-center">
              <h3 className="font-bold text-md text-slate-100 flex items-center gap-2">
                <Briefcase className="w-5 h-5 text-amber-500" /> Registrar Nuevo Lead de Remodelación
              </h3>
              <button 
                onClick={() => setIsNewLeadModalOpen(false)}
                className="text-slate-400 hover:text-white"
              >
                <X className="w-5 h-5" />
              </button>
            </div>

            <div className="p-5 space-y-4">
              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Nombre del Cliente *</label>
                  <input
                    type="text"
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    placeholder="Ej. Juan Pérez"
                    value={newLeadData.name}
                    onChange={(e) => setNewLeadData({...newLeadData, name: e.target.value})}
                  />
                </div>
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Celular / WhatsApp</label>
                  <input
                    type="text"
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    placeholder="Ej. +57 312 345 6789"
                    value={newLeadData.phone}
                    onChange={(e) => setNewLeadData({...newLeadData, phone: e.target.value})}
                  />
                </div>
              </div>

              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Correo Electrónico</label>
                  <input
                    type="email"
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    placeholder="correo@ejemplo.com"
                    value={newLeadData.email}
                    onChange={(e) => setNewLeadData({...newLeadData, email: e.target.value})}
                  />
                </div>
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Presupuesto Estimado (COP)</label>
                  <input
                    type="number"
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    placeholder="Ej. 15000000"
                    value={newLeadData.budget}
                    onChange={(e) => setNewLeadData({...newLeadData, budget: e.target.value})}
                  />
                </div>
              </div>

              <div className="grid grid-cols-2 gap-4">
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Ciudad</label>
                  <select
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    value={newLeadData.city}
                    onChange={(e) => setNewLeadData({...newLeadData, city: e.target.value})}
                  >
                    <option value="Bogotá">Bogotá</option>
                    <option value="Medellín">Medellín</option>
                    <option value="Cali">Cali</option>
                    <option value="Barranquilla">Barranquilla</option>
                    <option value="Bucaramanga">Bucaramanga</option>
                    <option value="Pereira">Pereira</option>
                  </select>
                </div>
                <div>
                  <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Barrio / Sector</label>
                  <input
                    type="text"
                    className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                    placeholder="Ej. Usaquén"
                    value={newLeadData.neighborhood}
                    onChange={(e) => setNewLeadData({...newLeadData, neighborhood: e.target.value})}
                  />
                </div>
              </div>

              <div>
                <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Tipo de Proyecto de Remodelación *</label>
                <input
                  type="text"
                  className="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none"
                  placeholder="Ej. Remodelación Baño Principal o Adecuación Local Comercial"
                  value={newLeadData.projectType}
                  onChange={(e) => setNewLeadData({...newLeadData, projectType: e.target.value})}
                />
              </div>

              <div>
                <label className="text-[11px] font-bold text-slate-400 uppercase block mb-1">Alcance o Detalles Deseados</label>
                <textarea
                  className="w-full bg-slate-950 border border-slate-800 rounded-xl p-3 text-sm text-slate-200 focus:ring-2 focus:ring-amber-500 focus:outline-none h-20"
                  placeholder="Ej. Desea enchape tipo madera, sanitario suspendido, lavamanos doble poceta de mármol."
                  value={newLeadData.notes}
                  onChange={(e) => setNewLeadData({...newLeadData, notes: e.target.value})}
                />
              </div>
            </div>

            <div className="p-5 bg-slate-950 border-t border-slate-800 flex justify-end gap-2">
              <button
                onClick={() => setIsNewLeadModalOpen(false)}
                className="bg-slate-800 hover:bg-slate-700 text-slate-300 px-4 py-2 rounded-xl text-sm transition"
              >
                Cancelar
              </button>
              <button
                onClick={handleCreateLead}
                className="bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-5 py-2 rounded-xl text-sm transition"
              >
                Registrar Lead
              </button>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}
