import React, { useState } from 'react';
import { Database, Cpu, FileText, TrendingUp, Newspaper, Shield, Layout, Zap, Server } from 'lucide-react';

const ArchitectureView = () => {
  const [selectedLayer, setSelectedLayer] = useState(null);

  const layers = [
    {
      id: 'presentation',
      name: 'Layer 1: Presentation Layer',
      icon: Layout,
      color: 'blue',
      components: [
        'Streamlit Web Interface',
        'Plotly Interactive Charts',
        'Multi-modal Display (Text + Tables + Graphs)',
        'User Input Forms',
        'Disclaimer Banner'
      ],
      responsibilities: [
        'User query input',
        'Response visualization',
        'Interactive chart rendering',
        'Compliance disclaimer display'
      ]
    },
    {
      id: 'orchestration',
      name: 'Layer 2: Orchestration Layer',
      icon: Zap,
      color: 'purple',
      components: [
        'Intent Classifier (LLM + Rules)',
        'Role Detector (Student/Trader/Researcher)',
        'LangChain Router',
        'Agent Coordinator',
        'Response Aggregator'
      ],
      responsibilities: [
        'Query understanding & classification',
        'Multi-agent routing',
        'Parallel execution management',
        'Context synthesis from multiple agents'
      ]
    },
    {
      id: 'agents',
      name: 'Layer 3: Multi-Agent RAG Layer',
      icon: Cpu,
      color: 'green',
      components: [
        'Document RAG Agent (Regulatory)',
        'Time-Series RAG Agent (Market Data)',
        'News RAG Agent (Current Events)',
        'Agent Communication Bus'
      ],
      responsibilities: [
        'Specialized domain processing',
        'Parallel data retrieval',
        'Domain-specific context generation',
        'Inter-agent coordination'
      ]
    },
    {
      id: 'processing',
      name: 'Layer 4: Processing & Intelligence Layer',
      icon: Server,
      color: 'orange',
      components: [
        'LLM: qwen2:7b-instruct (Ollama)',
        'Embedding Model: nomic-embed-text',
        'Computation Engine (RSI, MACD, YoY)',
        'Sentiment Analyzer (VADER)',
        'Self-RAG Validator'
      ],
      responsibilities: [
        'Natural language generation',
        'Vector embeddings creation',
        'Technical indicator computation',
        'Sentiment scoring',
        'Response self-validation'
      ]
    },
    {
      id: 'data',
      name: 'Layer 5: Data Storage Layer',
      icon: Database,
      color: 'indigo',
      components: [
        'ChromaDB (Vector Store)',
        'PostgreSQL (Structured Data - Optional)',
        'CSV/Pickle Cache (Time-Series)',
        'File System (PDF Storage)'
      ],
      responsibilities: [
        'Vector index management',
        'Structured data persistence',
        'Cache for fast retrieval',
        'Document storage'
      ]
    },
    {
      id: 'sources',
      name: 'Layer 6: Data Source Layer',
      icon: FileText,
      color: 'red',
      components: [
        'SEBI/RBI PDFs (Regulatory)',
        'yfinance API (NIFTY 50 OHLCV)',
        'Economic Times RSS Feed',
        'Moneycontrol RSS Feed',
        'Corporate Financial Reports'
      ],
      responsibilities: [
        'Raw data ingestion',
        'Real-time market data fetch',
        'News aggregation',
        'Regulatory document sourcing'
      ]
    },
    {
      id: 'compliance',
      name: 'Cross-Cutting: Compliance Guardrail',
      icon: Shield,
      color: 'rose',
      components: [
        'Advisory Keyword Filter',
        'Rule-Based Validator',
        'Self-RAG Compliance Check',
        'Disclaimer Injector'
      ],
      responsibilities: [
        'Block investment advice (buy/sell/target)',
        'Ensure educational tone',
        'Mandatory disclaimer injection',
        'Response sanitization'
      ]
    }
  ];

  const agentDetails = {
    document: {
      name: 'Document RAG Agent',
      icon: FileText,
      color: 'emerald',
      pipeline: [
        'PDF Ingestion (unstructured)',
        'Table Extraction',
        'Text Chunking (512 tokens, 50 overlap)',
        'Vector Embedding (nomic-embed-text)',
        'ChromaDB Indexing',
        'Retrieval (Standard RAG + HyDE)'
      ],
      dataSources: ['SEBI Circulars', 'RBI Guidelines', 'Policy PDFs']
    },
    timeseries: {
      name: 'Time-Series RAG Agent',
      icon: TrendingUp,
      color: 'sky',
      pipeline: [
        'yfinance Data Fetch (NIFTY 50)',
        'Data Normalization',
        'RSI Calculation (14-period)',
        'MACD Computation (12,26,9)',
        'YoY/QoQ Comparison',
        'CSV/Pickle Caching'
      ],
      dataSources: ['yfinance API', 'NSE Historical Data']
    },
    news: {
      name: 'News RAG Agent',
      icon: Newspaper,
      color: 'amber',
      pipeline: [
        'RSS Feed Scraping',
        'HTML Parsing (BeautifulSoup)',
        'Sentiment Scoring (VADER)',
        'Text Embedding',
        'ChromaDB Indexing',
        'BM25 + Semantic Search'
      ],
      dataSources: ['Economic Times RSS', 'Moneycontrol RSS']
    }
  };

  const colorMap = {
    blue: { bg: 'bg-blue-50', border: 'border-blue-500', text: 'text-blue-700', hover: 'hover:bg-blue-100' },
    purple: { bg: 'bg-purple-50', border: 'border-purple-500', text: 'text-purple-700', hover: 'hover:bg-purple-100' },
    green: { bg: 'bg-green-50', border: 'border-green-500', text: 'text-green-700', hover: 'hover:bg-green-100' },
    orange: { bg: 'bg-orange-50', border: 'border-orange-500', text: 'text-orange-700', hover: 'hover:bg-orange-100' },
    indigo: { bg: 'bg-indigo-50', border: 'border-indigo-500', text: 'text-indigo-700', hover: 'hover:bg-indigo-100' },
    red: { bg: 'bg-red-50', border: 'border-red-500', text: 'text-red-700', hover: 'hover:bg-red-100' },
    rose: { bg: 'bg-rose-50', border: 'border-rose-500', text: 'text-rose-700', hover: 'hover:bg-rose-100' },
    emerald: { bg: 'bg-emerald-50', border: 'border-emerald-500', text: 'text-emerald-700', hover: 'hover:bg-emerald-100' },
    sky: { bg: 'bg-sky-50', border: 'border-sky-500', text: 'text-sky-700', hover: 'hover:bg-sky-100' },
    amber: { bg: 'bg-amber-50', border: 'border-amber-500', text: 'text-amber-700', hover: 'hover:bg-amber-100' }
  };

  const LayerCard = ({ layer }) => {
    const colors = colorMap[layer.color];
    const Icon = layer.icon;
    const isSelected = selectedLayer === layer.id;

    return (
      <div
        onClick={() => setSelectedLayer(isSelected ? null : layer.id)}
        className={`${colors.bg} border-2 ${colors.border} rounded-lg p-6 cursor-pointer transition-all ${
          isSelected ? 'shadow-lg scale-105' : 'shadow hover:shadow-md'
        } ${colors.hover}`}
      >
        <div className="flex items-center gap-3 mb-4">
          <Icon className={`w-8 h-8 ${colors.text}`} />
          <h3 className={`text-lg font-bold ${colors.text}`}>{layer.name}</h3>
        </div>

        <div className="space-y-3">
          <div>
            <h4 className="font-semibold text-sm text-gray-700 mb-2">Components:</h4>
            <ul className="space-y-1">
              {layer.components.map((comp, idx) => (
                <li key={idx} className="text-sm text-gray-600 flex items-start">
                  <span className="text-gray-400 mr-2">▸</span>
                  <span>{comp}</span>
                </li>
              ))}
            </ul>
          </div>

          {isSelected && (
            <div className="mt-4 pt-4 border-t border-gray-300">
              <h4 className="font-semibold text-sm text-gray-700 mb-2">Responsibilities:</h4>
              <ul className="space-y-1">
                {layer.responsibilities.map((resp, idx) => (
                  <li key={idx} className="text-sm text-gray-600 flex items-start">
                    <span className="text-gray-400 mr-2">✓</span>
                    <span>{resp}</span>
                  </li>
                ))}
              </ul>
            </div>
          )}
        </div>
      </div>
    );
  };

  const AgentDetailCard = ({ agentKey }) => {
    const agent = agentDetails[agentKey];
    const colors = colorMap[agent.color];
    const Icon = agent.icon;

    return (
      <div className={`${colors.bg} border-2 ${colors.border} rounded-lg p-6`}>
        <div className="flex items-center gap-3 mb-4">
          <Icon className={`w-7 h-7 ${colors.text}`} />
          <h4 className={`font-bold ${colors.text}`}>{agent.name}</h4>
        </div>

        <div className="space-y-4">
          <div>
            <h5 className="font-semibold text-sm text-gray-700 mb-2">Processing Pipeline:</h5>
            <div className="space-y-2">
              {agent.pipeline.map((step, idx) => (
                <div key={idx} className="flex items-start gap-2">
                  <div className={`w-6 h-6 rounded-full ${colors.bg} border ${colors.border} flex items-center justify-center text-xs font-bold ${colors.text}`}>
                    {idx + 1}
                  </div>
                  <span className="text-sm text-gray-700 mt-0.5">{step}</span>
                </div>
              ))}
            </div>
          </div>

          <div>
            <h5 className="font-semibold text-sm text-gray-700 mb-2">Data Sources:</h5>
            <div className="flex flex-wrap gap-2">
              {agent.dataSources.map((source, idx) => (
                <span key={idx} className={`text-xs px-3 py-1 ${colors.bg} border ${colors.border} rounded-full ${colors.text} font-medium`}>
                  {source}
                </span>
              ))}
            </div>
          </div>
        </div>
      </div>
    );
  };

  return (
    <div className="w-full h-full bg-gradient-to-br from-slate-50 to-slate-100 p-8 overflow-auto">
      <div className="max-w-7xl mx-auto">
        {/* Header */}
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-slate-800 mb-2">FinSight-AI System Architecture</h1>
          <p className="text-slate-600">Layered Multi-Agent RAG Architecture for Indian Financial Markets</p>
          <p className="text-sm text-slate-500 mt-2">Click on any layer to see detailed responsibilities</p>
        </div>

        {/* Architecture Layers */}
        <div className="space-y-4 mb-12">
          {layers.map((layer) => (
            <React.Fragment key={layer.id}>
              <LayerCard layer={layer} />
              {layer.id !== 'compliance' && (
                <div className="flex justify-center">
                  <div className="text-3xl text-slate-400">↓</div>
                </div>
              )}
            </React.Fragment>
          ))}
        </div>

        {/* Agent Details Section */}
        <div className="mt-12 pt-8 border-t-4 border-slate-300">
          <h2 className="text-3xl font-bold text-slate-800 mb-6 text-center">Multi-Agent RAG Details</h2>
          
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
            <AgentDetailCard agentKey="document" />
            <AgentDetailCard agentKey="timeseries" />
            <AgentDetailCard agentKey="news" />
          </div>
        </div>

        {/* Data Flow Summary */}
        <div className="mt-12 bg-white rounded-lg shadow-lg p-8 border-2 border-slate-300">
          <h2 className="text-2xl font-bold text-slate-800 mb-6 text-center">End-to-End Data Flow</h2>
          
          <div className="space-y-3">
            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-blue-500 text-white flex items-center justify-center font-bold">1</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">User Query Input</div>
                <div className="text-sm text-slate-600">Streamlit interface captures natural language query</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-purple-500 text-white flex items-center justify-center font-bold">2</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">Intent Classification & Routing</div>
                <div className="text-sm text-slate-600">LLM-based classifier determines domain(s) and routes to appropriate agent(s)</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-green-500 text-white flex items-center justify-center font-bold">3</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">Parallel Agent Execution</div>
                <div className="text-sm text-slate-600">Document, Time-Series, and News agents process query simultaneously</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-orange-500 text-white flex items-center justify-center font-bold">4</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">Context Retrieval & Processing</div>
                <div className="text-sm text-slate-600">Vector search, numerical computation, and sentiment analysis</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-indigo-500 text-white flex items-center justify-center font-bold">5</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">LLM Response Generation</div>
                <div className="text-sm text-slate-600">qwen2:7b synthesizes context into coherent, role-appropriate response</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-rose-500 text-white flex items-center justify-center font-bold">6</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">Compliance Validation</div>
                <div className="text-sm text-slate-600">Guardrail filters advisory content, injects disclaimers</div>
              </div>
            </div>

            <div className="flex items-center gap-4">
              <div className="w-10 h-10 rounded-full bg-blue-500 text-white flex items-center justify-center font-bold">7</div>
              <div className="flex-1">
                <div className="font-semibold text-slate-800">Multi-Modal Output</div>
                <div className="text-sm text-slate-600">Display text explanation + charts + data tables + source citations</div>
              </div>
            </div>
          </div>
        </div>

        {/* Key Technologies */}
        <div className="mt-12 bg-gradient-to-r from-slate-700 to-slate-900 rounded-lg shadow-lg p-8 text-white">
          <h2 className="text-2xl font-bold mb-6 text-center">Core Technology Stack</h2>
          
          <div className="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div>
              <h4 className="font-semibold mb-2">LLM</h4>
              <p className="text-sm text-slate-300">qwen2:7b-instruct</p>
              <p className="text-xs text-slate-400">via Ollama</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Vector DB</h4>
              <p className="text-sm text-slate-300">ChromaDB</p>
              <p className="text-xs text-slate-400">nomic-embed-text</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Orchestration</h4>
              <p className="text-sm text-slate-300">LangChain</p>
              <p className="text-xs text-slate-400">Multi-agent routing</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">UI Framework</h4>
              <p className="text-sm text-slate-300">Streamlit</p>
              <p className="text-xs text-slate-400">Plotly charts</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Market Data</h4>
              <p className="text-sm text-slate-300">yfinance</p>
              <p className="text-xs text-slate-400">NIFTY 50 OHLCV</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Analytics</h4>
              <p className="text-sm text-slate-300">TA-Lib</p>
              <p className="text-xs text-slate-400">RSI, MACD, etc.</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Document Processing</h4>
              <p className="text-sm text-slate-300">unstructured</p>
              <p className="text-xs text-slate-400">PDF + tables</p>
            </div>
            <div>
              <h4 className="font-semibold mb-2">Data Processing</h4>
              <p className="text-sm text-slate-300">Pandas + NumPy</p>
              <p className="text-xs text-slate-400">Computation engine</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default ArchitectureView;
