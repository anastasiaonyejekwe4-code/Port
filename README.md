import React, { useState, useEffect } from 'react';
import { 
  Zap, 
  Video, 
  Mail, 
  Phone, 
  Instagram, 
  ArrowRight, 
  Layers,
  Sparkles,
  Play,
  X,
  ExternalLink,
  Eye,
  Camera,
  Compass
} from 'lucide-react';

const App = () => {
  const [scrolled, setScrolled] = useState(false);
  const [filter, setFilter] = useState('all');
  const [selectedProject, setSelectedProject] = useState(null);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const portfolioItems = [
    {
      id: 1,
      category: 'video',
      title: "Cinematic Motion Systems",
      desc: "Architecting temporal consistency for brand narratives. High-fidelity video synthesis.",
      detailedDesc: "A study in temporal coherence. By combining Higgsfield’s motion engine with custom-weighted prompts, I developed a workflow that maintains character and environment stability across complex 24-frame-per-second sequences.",
      img: "https://images.unsplash.com/photo-1620641788421-7a1c342ea42e?auto=format&fit=crop&q=80&w=1200",
      tag: "Video Synthesis",
      tools: ["Higgsfield AI", "Gemini 2.5", "Runway"],
      method: "Temporal Weighting"
    },
    {
      id: 2,
      category: 'image',
      title: "The Chiaroscuro Archive",
      desc: "Photorealistic AI portraits utilizing classical lighting principles and professional DSLR logic.",
      detailedDesc: "Translating 4 years of professional photography into the digital latent space. These assets utilize specific optical parameters—simulating f/1.8 depth of field and Rembrandt lighting to achieve human-centric realism.",
      img: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=1200",
      tag: "Optical Realism",
      tools: ["Midjourney V6", "Lightroom", "Stable Diffusion"],
      method: "Light Logic"
    },
    {
      id: 3,
      category: 'brand',
      title: "Synthetic Product Identity",
      desc: "Scaling brand visual assets through iterative AI generation and strategic consistency.",
      detailedDesc: "Designed to solve the 'scaling bottleneck' for digital brands. This system generates photorealistic product placements in infinite environments while maintaining 100% brand-design fidelity.",
      img: "https://images.unsplash.com/photo-1633167606207-d840b5070fc2?auto=format&fit=crop&q=80&w=1200",
      tag: "Brand Intelligence",
      tools: ["Dall-E 3", "Photoshop Generative Fill", "Canvas"],
      method: "Fidelity Mapping"
    }
  ];

  const filteredItems = filter === 'all' ? portfolioItems : portfolioItems.filter(item => item.category === filter);

  return (
    <div className="min-h-screen bg-[#030303] text-zinc-100 selection:bg-purple-900/50 overflow-x-hidden font-sans">
      {/* Navigation */}
      <nav className={`fixed w-full z-50 transition-all duration-500 ${scrolled ? 'bg-black/90 backdrop-blur-xl border-b border-white/5 py-4' : 'bg-transparent py-8'}`}>
        <div className="container mx-auto px-6 flex justify-between items-center">
          <div className="flex items-center gap-3 cursor-pointer" onClick={() => window.scrollTo(0, 0)}>
            <div className="w-8 h-8 bg-zinc-100 rounded-sm flex items-center justify-center">
              <Compass className="w-5 h-5 text-black" />
            </div>
            <span className="text-lg font-bold tracking-widest uppercase">EBUBE <span className="text-zinc-500 font-light">ANASTASIA</span></span>
          </div>
          <div className="hidden md:flex gap-12 text-[9px] font-bold uppercase tracking-[0.3em] text-zinc-500">
            <a href="#work" className="hover:text-white transition">Portfolio</a>
            <a href="#about" className="hover:text-white transition">Strategy</a>
            <a href="https://www.instagram.com/astraluminate_" target="_blank" className="hover:text-white transition">Instagram</a>
          </div>
          <a href="#contact" className="px-8 py-2.5 bg-zinc-100 text-black text-[10px] font-black uppercase tracking-widest rounded-sm hover:bg-purple-600 hover:text-white transition duration-500">
            Enquire
          </a>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative min-h-screen flex items-center pt-24">
        <div className="container mx-auto px-6 relative z-10">
          <div className="max-w-6xl">
            <div className="inline-flex items-center gap-3 px-4 py-1 rounded-sm bg-white/5 border border-white/10 mb-10">
              <div className="w-1.5 h-1.5 rounded-full bg-purple-500 animate-pulse" />
              <span className="text-[10px] font-bold tracking-[0.2em] uppercase text-zinc-400">Generative Architect & Brand Strategist</span>
            </div>
            
            <h1 className="text-5xl md:text-[100px] font-light leading-[1] tracking-tight mb-10">
              Transforming <span className="italic font-serif">Visionary Concepts</span> into <span className="font-bold text-white">Synthetic Realities.</span>
            </h1>

            <div className="grid md:grid-cols-2 gap-12 items-end">
              <p className="text-lg md:text-xl text-zinc-400 font-light leading-relaxed">
                I am Ebube Anastasia. I specialize in the convergence of <span className="text-white">Professional Photography</span> and <span className="text-white">Advanced Generative AI</span>. I bridge the gap between creative intuition and technical precision to deliver high-fidelity visual systems for forward-thinking brands.
              </p>
              <div className="flex gap-6">
                <a href="#work" className="px-8 py-4 bg-zinc-100 text-black font-bold text-xs uppercase tracking-widest rounded-sm hover:bg-purple-600 hover:text-white transition duration-500 flex items-center gap-3">
                  View Works <ArrowRight className="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
        
        {/* Subtle Background Element */}
        <div className="absolute top-1/2 right-0 -translate-y-1/2 w-1/3 h-full bg-gradient-to-l from-purple-900/10 to-transparent pointer-events-none" />
      </section>

      {/* Work Grid */}
      <section id="work" className="py-32 border-t border-white/5">
        <div className="container mx-auto px-6">
          <div className="flex flex-col md:flex-row md:items-end justify-between mb-24">
            <div className="max-w-2xl">
              <h2 className="text-3xl md:text-5xl font-bold tracking-tight mb-6 uppercase">The Archive.</h2>
              <p className="text-zinc-500 text-lg font-light leading-relaxed">A curated collection of AI-synthesized media, ranging from commercial brand assets to cinematic explorations in motion.</p>
            </div>
            <div className="flex gap-8 mt-10 md:mt-0 text-[10px] font-bold uppercase tracking-widest text-zinc-600">
              {['all', 'image', 'video', 'brand'].map((cat) => (
                <button 
                  key={cat}
                  onClick={() => setFilter(cat)}
                  className={`transition-all ${filter === cat ? 'text-white border-b-2 border-white pb-2' : 'hover:text-white'}`}
                >
                  {cat}
                </button>
              ))}
            </div>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-12">
            {filteredItems.map((item) => (
              <div key={item.id} className="group relative cursor-pointer" onClick={() => setSelectedProject(item)}>
                <div className="relative aspect-[10/12] bg-zinc-900 overflow-hidden border border-white/5 transition-all duration-700">
                  <img src={item.img} className="w-full h-full object-cover transition duration-1000 group-hover:scale-105 group-hover:opacity-40 grayscale group-hover:grayscale-0" alt={item.title} />
                  
                  <div className="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-all duration-500">
                    <div className="w-14 h-14 bg-white rounded-full flex items-center justify-center text-black">
                      <Eye className="w-5 h-5" />
                    </div>
                  </div>

                  <div className="absolute bottom-10 left-10 right-10 group-hover:opacity-0 transition duration-500">
                    <span className="text-[9px] font-bold uppercase tracking-[0.2em] text-purple-400 mb-2 block">{item.tag}</span>
                    <h3 className="text-2xl font-bold tracking-tight">{item.title}</h3>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Project Modal */}
      {selectedProject && (
        <div className="fixed inset-0 z-[100] flex items-center justify-center p-4">
          <div className="absolute inset-0 bg-black/98 backdrop-blur-2xl" onClick={() => setSelectedProject(null)} />
          <div className="relative w-full max-w-5xl bg-[#0a0a0a] border border-white/10 overflow-hidden flex flex-col md:flex-row shadow-2xl animate-in fade-in zoom-in-95 duration-500">
            <button 
              onClick={() => setSelectedProject(null)}
              className="absolute top-6 right-6 z-10 p-2 text-zinc-500 hover:text-white transition"
            >
              <X className="w-8 h-8 font-light" />
            </button>

            <div className="w-full md:w-1/2">
              <img src={selectedProject.img} className="w-full h-full object-cover" alt={selectedProject.title} />
            </div>

            <div className="w-full md:w-1/2 p-12 md:p-16 flex flex-col justify-center">
              <span className="text-zinc-500 font-bold text-[10px] uppercase tracking-[0.4em] mb-4">Case Study</span>
              <h2 className="text-4xl font-bold mb-8 tracking-tight">{selectedProject.title}</h2>
              <p className="text-zinc-400 text-lg mb-10 font-light leading-relaxed">
                {selectedProject.detailedDesc}
              </p>
              
              <div className="space-y-6 mb-12">
                <div className="flex justify-between items-center border-b border-white/5 pb-4">
                  <span className="text-[10px] font-bold uppercase text-zinc-500">Methodology</span>
                  <span className="text-xs text-white">{selectedProject.method}</span>
                </div>
                <div className="flex justify-between items-center border-b border-white/5 pb-4">
                  <span className="text-[10px] font-bold uppercase text-zinc-500">Software Stack</span>
                  <div className="flex gap-2">
                    {selectedProject.tools.map(t => <span key={t} className="text-[10px] text-zinc-300">{t}</span>)}
                  </div>
                </div>
              </div>

              <button className="flex items-center gap-4 text-[10px] font-black uppercase tracking-widest text-white group">
                Open Full Gallery <ArrowRight className="w-4 h-4 group-hover:translate-x-2 transition" />
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Strategy / About */}
      <section id="about" className="py-32 bg-white/[0.01]">
        <div className="container mx-auto px-6">
          <div className="grid lg:grid-cols-2 gap-24 items-center">
            <div>
              <h2 className="text-3xl md:text-5xl font-bold mb-12 uppercase tracking-tighter">Professional <span className="text-zinc-500 font-light italic">Synthesis.</span></h2>
              <div className="space-y-16">
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">01 / The Visual Eye</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">As the official photographer for Nnamdi Azikiwe University, I developed a deep understanding of light physics and composition. I apply this rigorous DSLR logic to AI prompting, ensuring every asset obeys the laws of optics.</p>
                </div>
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">02 / Strategic Context</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">Art without strategy is noise. I leverage my Marketing background to ensure that AI-generated visuals align with brand positioning, target demographics, and market psychological triggers.</p>
                </div>
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">03 / Motion Fidelity</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">Solving the temporal consistency challenge. I specialize in generating AI video content (Higgsfield, Runway) that maintains environmental and structural stability, suitable for high-end commercial use.</p>
                </div>
              </div>
            </div>
            <div className="relative">
               <div className="aspect-[3/4] bg-zinc-900 border border-white/10 grayscale flex items-center justify-center p-4">
                  <img src="https://images.unsplash.com/photo-1492691523567-6170c3605d6b?auto=format&fit=crop&q=80&w=800" className="w-full h-full object-cover opacity-50" alt="Creative Concept" />
                  <div className="absolute inset-0 flex flex-col items-center justify-center text-center p-10">
                    <p className="text-[10px] font-bold uppercase tracking-[0.5em] mb-4">Artistic Identity</p>
                    <h3 className="text-4xl font-serif italic text-white mb-6">Astraluminate</h3>
                    <div className="w-12 h-px bg-white/20" />
                  </div>
               </div>
            </div>
import React, { useState, useEffect } from 'react';
import { 
  Zap, 
  Video, 
  Mail, 
  Phone, 
  Instagram, 
  ArrowRight, 
  Layers,
  Sparkles,
  Play,
  X,
  ExternalLink,
  Eye,
  Camera,
  Compass
} from 'lucide-react';

const App = () => {
  const [scrolled, setScrolled] = useState(false);
  const [filter, setFilter] = useState('all');
  const [selectedProject, setSelectedProject] = useState(null);

  useEffect(() => {
    const handleScroll = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  const portfolioItems = [
    {
      id: 1,
      category: 'video',
      title: "Cinematic Motion Systems",
      desc: "Architecting temporal consistency for brand narratives. High-fidelity video synthesis.",
      detailedDesc: "A study in temporal coherence. By combining Higgsfield’s motion engine with custom-weighted prompts, I developed a workflow that maintains character and environment stability across complex 24-frame-per-second sequences.",
      img: "https://images.unsplash.com/photo-1620641788421-7a1c342ea42e?auto=format&fit=crop&q=80&w=1200",
      tag: "Video Synthesis",
      tools: ["Higgsfield AI", "Gemini 2.5", "Runway"],
      method: "Temporal Weighting"
    },
    {
      id: 2,
      category: 'image',
      title: "The Chiaroscuro Archive",
      desc: "Photorealistic AI portraits utilizing classical lighting principles and professional DSLR logic.",
      detailedDesc: "Translating 4 years of professional photography into the digital latent space. These assets utilize specific optical parameters—simulating f/1.8 depth of field and Rembrandt lighting to achieve human-centric realism.",
      img: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=1200",
      tag: "Optical Realism",
      tools: ["Midjourney V6", "Lightroom", "Stable Diffusion"],
      method: "Light Logic"
    },
    {
      id: 3,
      category: 'brand',
      title: "Synthetic Product Identity",
      desc: "Scaling brand visual assets through iterative AI generation and strategic consistency.",
      detailedDesc: "Designed to solve the 'scaling bottleneck' for digital brands. This system generates photorealistic product placements in infinite environments while maintaining 100% brand-design fidelity.",
      img: "https://images.unsplash.com/photo-1633167606207-d840b5070fc2?auto=format&fit=crop&q=80&w=1200",
      tag: "Brand Intelligence",
      tools: ["Dall-E 3", "Photoshop Generative Fill", "Canvas"],
      method: "Fidelity Mapping"
    }
  ];

  const filteredItems = filter === 'all' ? portfolioItems : portfolioItems.filter(item => item.category === filter);

  return (
    <div className="min-h-screen bg-[#030303] text-zinc-100 selection:bg-purple-900/50 overflow-x-hidden font-sans">
      {/* Navigation */}
      <nav className={`fixed w-full z-50 transition-all duration-500 ${scrolled ? 'bg-black/90 backdrop-blur-xl border-b border-white/5 py-4' : 'bg-transparent py-8'}`}>
        <div className="container mx-auto px-6 flex justify-between items-center">
          <div className="flex items-center gap-3 cursor-pointer" onClick={() => window.scrollTo(0, 0)}>
            <div className="w-8 h-8 bg-zinc-100 rounded-sm flex items-center justify-center">
              <Compass className="w-5 h-5 text-black" />
            </div>
            <span className="text-lg font-bold tracking-widest uppercase">EBUBE <span className="text-zinc-500 font-light">ANASTASIA</span></span>
          </div>
          <div className="hidden md:flex gap-12 text-[9px] font-bold uppercase tracking-[0.3em] text-zinc-500">
            <a href="#work" className="hover:text-white transition">Portfolio</a>
            <a href="#about" className="hover:text-white transition">Strategy</a>
            <a href="https://www.instagram.com/astraluminate_" target="_blank" className="hover:text-white transition">Instagram</a>
          </div>
          <a href="#contact" className="px-8 py-2.5 bg-zinc-100 text-black text-[10px] font-black uppercase tracking-widest rounded-sm hover:bg-purple-600 hover:text-white transition duration-500">
            Enquire
          </a>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative min-h-screen flex items-center pt-24">
        <div className="container mx-auto px-6 relative z-10">
          <div className="max-w-6xl">
            <div className="inline-flex items-center gap-3 px-4 py-1 rounded-sm bg-white/5 border border-white/10 mb-10">
              <div className="w-1.5 h-1.5 rounded-full bg-purple-500 animate-pulse" />
              <span className="text-[10px] font-bold tracking-[0.2em] uppercase text-zinc-400">Generative Architect & Brand Strategist</span>
            </div>
            
            <h1 className="text-5xl md:text-[100px] font-light leading-[1] tracking-tight mb-10">
              Transforming <span className="italic font-serif">Visionary Concepts</span> into <span className="font-bold text-white">Synthetic Realities.</span>
            </h1>

            <div className="grid md:grid-cols-2 gap-12 items-end">
              <p className="text-lg md:text-xl text-zinc-400 font-light leading-relaxed">
                I am Ebube Anastasia. I specialize in the convergence of <span className="text-white">Professional Photography</span> and <span className="text-white">Advanced Generative AI</span>. I bridge the gap between creative intuition and technical precision to deliver high-fidelity visual systems for forward-thinking brands.
              </p>
              <div className="flex gap-6">
                <a href="#work" className="px-8 py-4 bg-zinc-100 text-black font-bold text-xs uppercase tracking-widest rounded-sm hover:bg-purple-600 hover:text-white transition duration-500 flex items-center gap-3">
                  View Works <ArrowRight className="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
        
        {/* Subtle Background Element */}
        <div className="absolute top-1/2 right-0 -translate-y-1/2 w-1/3 h-full bg-gradient-to-l from-purple-900/10 to-transparent pointer-events-none" />
      </section>

      {/* Work Grid */}
      <section id="work" className="py-32 border-t border-white/5">
        <div className="container mx-auto px-6">
          <div className="flex flex-col md:flex-row md:items-end justify-between mb-24">
            <div className="max-w-2xl">
              <h2 className="text-3xl md:text-5xl font-bold tracking-tight mb-6 uppercase">The Archive.</h2>
              <p className="text-zinc-500 text-lg font-light leading-relaxed">A curated collection of AI-synthesized media, ranging from commercial brand assets to cinematic explorations in motion.</p>
            </div>
            <div className="flex gap-8 mt-10 md:mt-0 text-[10px] font-bold uppercase tracking-widest text-zinc-600">
              {['all', 'image', 'video', 'brand'].map((cat) => (
                <button 
                  key={cat}
                  onClick={() => setFilter(cat)}
                  className={`transition-all ${filter === cat ? 'text-white border-b-2 border-white pb-2' : 'hover:text-white'}`}
                >
                  {cat}
                </button>
              ))}
            </div>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-12">
            {filteredItems.map((item) => (
              <div key={item.id} className="group relative cursor-pointer" onClick={() => setSelectedProject(item)}>
                <div className="relative aspect-[10/12] bg-zinc-900 overflow-hidden border border-white/5 transition-all duration-700">
                  <img src={item.img} className="w-full h-full object-cover transition duration-1000 group-hover:scale-105 group-hover:opacity-40 grayscale group-hover:grayscale-0" alt={item.title} />
                  
                  <div className="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-all duration-500">
                    <div className="w-14 h-14 bg-white rounded-full flex items-center justify-center text-black">
                      <Eye className="w-5 h-5" />
                    </div>
                  </div>

                  <div className="absolute bottom-10 left-10 right-10 group-hover:opacity-0 transition duration-500">
                    <span className="text-[9px] font-bold uppercase tracking-[0.2em] text-purple-400 mb-2 block">{item.tag}</span>
                    <h3 className="text-2xl font-bold tracking-tight">{item.title}</h3>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Project Modal */}
      {selectedProject && (
        <div className="fixed inset-0 z-[100] flex items-center justify-center p-4">
          <div className="absolute inset-0 bg-black/98 backdrop-blur-2xl" onClick={() => setSelectedProject(null)} />
          <div className="relative w-full max-w-5xl bg-[#0a0a0a] border border-white/10 overflow-hidden flex flex-col md:flex-row shadow-2xl animate-in fade-in zoom-in-95 duration-500">
            <button 
              onClick={() => setSelectedProject(null)}
              className="absolute top-6 right-6 z-10 p-2 text-zinc-500 hover:text-white transition"
            >
              <X className="w-8 h-8 font-light" />
            </button>

            <div className="w-full md:w-1/2">
              <img src={selectedProject.img} className="w-full h-full object-cover" alt={selectedProject.title} />
            </div>

            <div className="w-full md:w-1/2 p-12 md:p-16 flex flex-col justify-center">
              <span className="text-zinc-500 font-bold text-[10px] uppercase tracking-[0.4em] mb-4">Case Study</span>
              <h2 className="text-4xl font-bold mb-8 tracking-tight">{selectedProject.title}</h2>
              <p className="text-zinc-400 text-lg mb-10 font-light leading-relaxed">
                {selectedProject.detailedDesc}
              </p>
              
              <div className="space-y-6 mb-12">
                <div className="flex justify-between items-center border-b border-white/5 pb-4">
                  <span className="text-[10px] font-bold uppercase text-zinc-500">Methodology</span>
                  <span className="text-xs text-white">{selectedProject.method}</span>
                </div>
                <div className="flex justify-between items-center border-b border-white/5 pb-4">
                  <span className="text-[10px] font-bold uppercase text-zinc-500">Software Stack</span>
                  <div className="flex gap-2">
                    {selectedProject.tools.map(t => <span key={t} className="text-[10px] text-zinc-300">{t}</span>)}
                  </div>
                </div>
              </div>

              <button className="flex items-center gap-4 text-[10px] font-black uppercase tracking-widest text-white group">
                Open Full Gallery <ArrowRight className="w-4 h-4 group-hover:translate-x-2 transition" />
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Strategy / About */}
      <section id="about" className="py-32 bg-white/[0.01]">
        <div className="container mx-auto px-6">
          <div className="grid lg:grid-cols-2 gap-24 items-center">
            <div>
              <h2 className="text-3xl md:text-5xl font-bold mb-12 uppercase tracking-tighter">Professional <span className="text-zinc-500 font-light italic">Synthesis.</span></h2>
              <div className="space-y-16">
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">01 / The Visual Eye</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">As the official photographer for Nnamdi Azikiwe University, I developed a deep understanding of light physics and composition. I apply this rigorous DSLR logic to AI prompting, ensuring every asset obeys the laws of optics.</p>
                </div>
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">02 / Strategic Context</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">Art without strategy is noise. I leverage my Marketing background to ensure that AI-generated visuals align with brand positioning, target demographics, and market psychological triggers.</p>
                </div>
                <div>
                  <h4 className="text-[10px] font-bold uppercase tracking-[0.4em] text-purple-500 mb-4">03 / Motion Fidelity</h4>
                  <p className="text-zinc-400 text-lg font-light leading-relaxed">Solving the temporal consistency challenge. I specialize in generating AI video content (Higgsfield, Runway) that maintains environmental and structural stability, suitable for high-end commercial use.</p>
                </div>
              </div>
            </div>
            <div className="relative">
               <div className="aspect-[3/4] bg-zinc-900 border border-white/10 grayscale flex items-center justify-center p-4">
                  <img src="https://images.unsplash.com/photo-1492691523567-6170c3605d6b?auto=format&fit=crop&q=80&w=800" className="w-full h-full object-cover opacity-50" alt="Creative Concept" />
                  <div className="absolute inset-0 flex flex-col items-center justify-center text-center p-10">
                    <p className="text-[10px] font-bold uppercase tracking-[0.5em] mb-4">Artistic Identity</p>
                    <h3 className="text-4xl font-serif italic text-white mb-6">Astraluminate</h3>
                    <div className="w-12 h-px bg-white/20" />
                  </div>
               </div>
            </div>
          </div>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-32">
        <div className="container mx-auto px-6">
          <div className="border border-white/10 p-16 md:p-32 text-center relative overflow-hidden">
            <h2 className="text-4xl md:text-7xl font-bold tracking-tight uppercase mb-12">Let's Define the <br /><span className="text-zinc-500 italic font-serif">Future of Media.</span></h2>
            
            <div className="flex flex-col md:flex-row justify-center items-center gap-12 text-sm font-bold tracking-[0.2em] mb-20 text-zinc-400 uppercase">
              <a href="mailto:anastasiaonyejekwe4@gmail.com" className="hover:text-white transition">anastasiaonyejekwe4@gmail.com</a>
              <div className="hidden md:block w-px h-6 bg-white/10" />
              <a href="tel:07016880579" className="hover:text-white transition">07016880579</a>
              <div className="hidden md:block w-px h-6 bg-white/10" />
              <a href="https://www.instagram.com/astraluminate_" target="_blank" className="hover:text-white transition">@astraluminate_</a>
            </div>

            <button className="px-14 py-6 border border-zinc-100 text-zinc-100 hover:bg-zinc-100 hover:text-black transition-all duration-500 font-bold uppercase text-[10px] tracking-[0.4em]">
              Send Inquiries
            </button>
          </div>
        </div>
      </section>

      <footer className="py-20 text-center text-zinc-700 text-[9px] font-bold uppercase tracking-[0.6em] border-t border-white/5">
        &copy; 2025 EBUBE ANASTASIA &bull; ASTRALUMINATE.AI
      </footer>
    </div>
  );
};

export default App;
