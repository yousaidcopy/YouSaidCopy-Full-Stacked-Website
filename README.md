# YouSaidCopy-Full-Stacked-Website
import React, { useState, useRef, useEffect } from 'react';
import { motion } from 'framer-motion';
import { Canvas, useFrame, useThree } from '@react-three/fiber';
import { OrbitControls, Environment, useGLTF, useTexture } from '@react-three/drei';
import { Mail, Phone, MapPin, ChevronDown, Menu, X, Send, CheckCircle, AlertCircle } from 'lucide-react';

// Mock data for portfolio items
const portfolioItems = [
  { id: 1, title: 'E-commerce Brand Revamp', category: 'Website Copy & SEO', description: 'Increased conversion rate by 185% with AI-optimized product descriptions and funnel copy.' },
  { id: 2, title: 'SaaS Launch Campaign', category: 'Social Media & Ads', description: 'Generated 12,000+ qualified leads in 30 days through viral content systems and targeted ad sequences.' },
  { id: 3, title: 'Financial Newsletter', category: 'Email Marketing', description: 'Grew subscriber base by 300% with automated content workflows and conversion-focused email sequences.' },
  { id: 4, title: 'Tech Startup Rebrand', category: 'Brand Messaging', description: 'Developed complete brand voice guidelines that increased customer retention by 42%.' },
  { id: 5, title: 'AI Content Engine', category: 'AI Automation', description: 'Built custom GPT workflows that reduced content production time by 70% while maintaining quality.' },
  { id: 6, title: 'Fitness App Growth', category: 'Social Media Management', description: 'Grew Instagram following from 5K to 85K in 4 months with data-driven content strategies.' }
];

// 3D Scene Components
const RotatingGlobe = () => {
  const { viewport } = useThree();
  const [nodes, materials] = useGLTF('/globe.glb');
  
  useFrame((state) => {
    if (nodes.scene) {
      nodes.scene.rotation.y += 0.005;
      nodes.scene.rotation.x = Math.sin(state.clock.elapsedTime * 0.2) * 0.1;
    }
  });

  return (
    <group scale={viewport.width > 768 ? 1.5 : 0.8}>
      <primitive object={nodes.scene} />
      <Environment preset="city" />
    </group>
  );
};

const AnimatedBackground = () => {
  const particles = Array.from({ length: 50 }, (_, i) => ({
    id: i,
    position: [Math.random() * 10 - 5, Math.random() * 10 - 5, Math.random() * 10 - 5],
    size: Math.random() * 0.3 + 0.1,
    speed: Math.random() * 0.01 + 0.005
  }));

  return (
    <group>
      {particles.map((particle) => (
        <mesh key={particle.id} position={particle.position}>
          <sphereGeometry args={[particle.size, 16, 16]} />
          <meshStandardMaterial 
            color="#00ffff" 
            emissive="#00ffff" 
            emissiveIntensity={2} 
            transparent 
            opacity={0.7} 
          />
        </mesh>
      ))}
    </group>
  );
};

const App = () => {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);
  const [activeSection, setActiveSection] = useState('home');
  const [formData, setFormData] = useState({ name: '', email: '', subject: '', message: '' });
  const [formErrors, setFormErrors] = useState({});
  const [formStatus, setFormStatus] = useState({ success: false, message: '' });
  const [expandedService, setExpandedService] = useState(null);
  
  const sections = {
    home: useRef(null),
    services: useRef(null),
    portfolio: useRef(null),
    about: useRef(null),
    contact: useRef(null)
  };

  // Handle scroll spy
  useEffect(() => {
    const handleScroll = () => {
      const scrollPosition = window.scrollY + 100;
      
      Object.entries(sections).forEach(([key, ref]) => {
        if (ref.current) {
          const sectionTop = ref.current.offsetTop;
          const sectionHeight = ref.current.offsetHeight;
          
          if (scrollPosition >= sectionTop && scrollPosition < sectionTop + sectionHeight) {
            setActiveSection(key);
          }
        }
      });
    };

    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, []);

  // Handle form submission
  const handleSubmit = (e) => {
    e.preventDefault();
    
    // Client-side validation
    const errors = {};
    if (!formData.name.trim()) errors.name = 'Name is required';
    if (!formData.email.trim()) {
      errors.email = 'Email is required';
    } else if (!/^\S+@\S+\.\S+$/.test(formData.email)) {
      errors.email = 'Invalid email format';
    }
    if (!formData.subject.trim()) errors.subject = 'Subject is required';
    if (!formData.message.trim()) errors.message = 'Message is required';
    
    if (Object.keys(errors).length > 0) {
      setFormErrors(errors);
      return;
    }

    // Mock form submission (would connect to backend in production)
    setFormStatus({ 
      success: true, 
      message: 'Thank you! Your message has been sent. We\'ll respond within 24 hours.' 
    });
    
    // Reset form
    setFormData({ name: '', email: '', subject: '', message: '' });
    setFormErrors({});
    
    // Reset status after 5 seconds
    setTimeout(() => setFormStatus({ success: false, message: '' }), 5000);
  };

  // Handle navigation
  const scrollToSection = (section) => {
    sections[section].current?.scrollIntoView({ behavior: 'smooth' });
    setMobileMenuOpen(false);
  };

  // Service descriptions for expandable sections
  const specializedServices = [
    { 
      title: 'Content Writing Services', 
      description: 'Premium copywriting for websites, blogs, product descriptions, and sales pages across all industries. We blend human creativity with AI efficiency to deliver content that ranks and converts.',
      icon: '✍️'
    },
    { 
      title: 'Graphic Design', 
      description: 'Complete visual identity systems including logos, social media templates, infographics, and branding assets designed to make your brand instantly recognizable and memorable.',
      icon: '🎨'
    },
    { 
      title: 'AI Automation', 
      description: 'Custom AI workflows that automate content creation, scheduling, and distribution across platforms. We integrate tools like n8n, Zapier, and custom GPTs to create self-running marketing systems.',
      icon: '🤖'
    },
    { 
      title: 'Professional Editing', 
      description: 'Expert rewriting, translation, and editing services to refine your existing content. We ensure clarity, brand consistency, and maximum impact across all communications.',
      icon: '✨'
    },
    { 
      title: 'Social Media Workflows', 
      description: 'End-to-end social media management systems powered by AI. From content calendars to automated posting and performance analytics, we handle everything while you focus on your business.',
      icon: '📱'
    },
    { 
      title: 'Freelance Micro-Services', 
      description: 'Rapid-response digital support for urgent projects - from last-minute ad copy to emergency website updates. Get professional quality with 24-hour turnaround times.',
      icon: '⚡'
    }
  ];

  return (
    <div className="font-inter bg-[#0a0a0a] text-white min-h-screen overflow-x-hidden">
      {/* Navigation Bar */}
      <motion.nav 
        initial={{ y: -100 }}
        animate={{ y: 0 }}
        className="fixed w-full z-50 bg-black/80 backdrop-blur-sm border-b border-purple-900/30 px-4 py-3"
      >
        <div className="max-w-7xl mx-auto flex justify-between items-center">
          <div 
            className="text-cyan-300 font-poppins font-bold text-xl cursor-pointer"
            onClick={() => scrollToSection('home')}
          >
            YouSaidCopy
            <span className="text-purple-400 ml-1">.</span>
          </div>
          
          {/* Desktop Navigation */}
          <div className="hidden md:flex space-x-12">
            {Object.keys(sections).map((section) => (
              <button
                key={section}
                onClick={() => scrollToSection(section)}
                className={`relative font-medium transition-all ${
                  activeSection === section 
                    ? 'text-cyan-300' 
                    : 'text-gray-300 hover:text-white'
                }`}
              >
                {section.charAt(0).toUpperCase() + section.slice(1)}
                {activeSection === section && (
                  <motion.div
                    layoutId="nav-indicator"
                    className="absolute -bottom-1 left-0 w-full h-0.5 bg-cyan-300"
                    initial={{ opacity: 0 }}
                    animate={{ opacity: 1 }}
                  />
                )}
              </button>
            ))}
          </div>
          
          {/* Mobile Menu Button */}
          <button 
            className="md:hidden text-cyan-300 focus:outline-none"
            onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
          >
            {mobileMenuOpen ? <X size={28} /> : <Menu size={28} />}
          </button>
        </div>
        
        {/* Mobile Menu */}
        {mobileMenuOpen && (
          <motion.div
            initial={{ opacity: 0, y: -20 }}
            animate={{ opacity: 1, y: 0 }}
            className="md:hidden absolute top-full left-0 w-full bg-black/90 border-b border-purple-900/30 py-4"
          >
            <div className="flex flex-col space-y-4 px-4">
              {Object.keys(sections).map((section) => (
                <button
                  key={section}
                  onClick={() => scrollToSection(section)}
                  className={`text-left py-2 font-medium ${
                    activeSection === section 
                      ? 'text-cyan-300' 
                      : 'text-gray-300 hover:text-white'
                  }`}
                >
                  {section.charAt(0).toUpperCase() + section.slice(1)}
                </button>
              ))}
            </div>
          </motion.div>
        )}
      </motion.nav>

      {/* Hero Section */}
      <section 
        ref={sections.home}
        className="pt-24 pb-16 min-h-screen flex items-center relative overflow-hidden"
      >
        <div className="absolute inset-0 bg-gradient-to-b from-purple-900/10 to-transparent" />
        <div className="absolute top-0 left-0 w-full h-full opacity-10">
          <div className="absolute top-1/4 left-10 w-64 h-64 bg-cyan-500 rounded-full filter blur-3xl animate-pulse" />
          <div className="absolute bottom-1/4 right-10 w-96 h-96 bg-purple-500 rounded-full filter blur-3xl animate-pulse delay-1000" />
        </div>
        
        <div className="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row items-center gap-16">
          <div className="lg:w-1/2 space-y-8">
            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ duration: 0.8 }}
              className="space-y-6"
            >
              <motion.h1 
                className="font-poppins text-5xl md:text-6xl lg:text-7xl font-bold leading-tight"
                initial={{ opacity: 0, x: -50 }}
                animate={{ opacity: 1, x: 0 }}
                transition={{ delay: 0.3 }}
              >
                GROW FASTER WITH{' '}
                <span className="bg-gradient-to-r from-cyan-300 to-purple-400 bg-clip-text text-transparent">
                  SMART CONTENT & AI
                </span>
              </motion.h1>
              
              <motion.p 
                className="text-xl text-gray-300 max-w-2xl"
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                transition={{ delay: 0.5 }}
              >
                YouSaidCopy builds online presence, marketing systems, and strategies that actually convert.
              </motion.p>
              
              <motion.div
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ delay: 0.7 }}
              >
                <button 
                  onClick={() => scrollToSection('contact')}
                  className="bg-gradient-to-r from-cyan-400 to-cyan-600 text-black font-bold py-4 px-8 rounded-lg text-lg hover:from-cyan-300 hover:to-cyan-500 transition-all transform hover:scale-105 shadow-lg hover:shadow-cyan-500/30 flex items-center"
                >
                  Start Your Project <ChevronDown className="ml-2" size={20} />
                </button>
              </motion.div>
            </motion.div>
          </div>
          
          <div className="lg:w-1/2 h-[500px] w-full">
            <Canvas camera={{ position: [0, 0, 5], fov: 50 }}>
              <ambientLight intensity={0.5} />
              <pointLight position={[10, 10, 10]} intensity={1} />
              <spotLight position={[0, 10, 0]} angle={0.15} penumbra={1} intensity={1} castShadow />
              <AnimatedBackground />
              <RotatingGlobe />
              <OrbitControls 
                enableZoom={false} 
                enablePan={false} 
                autoRotate 
                autoRotateSpeed={0.5}
                maxPolarAngle={Math.PI / 2.2}
                minPolarAngle={Math.PI / 2.5}
              />
            </Canvas>
          </div>
        </div>
      </section>

      {/* What We Do Section */}
      <section ref={sections.services} className="py-24 bg-black/50 border-y border-purple-900/30">
        <div className="max-w-7xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              <span className="text-cyan-300">Our</span> Core Services
            </h2>
            <p className="text-xl text-gray-300 max-w-3xl mx-auto">
              High-impact copywriting, digital marketing, AI-powered content creation, and social-media management
            </p>
          </motion.div>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            {[
              { title: 'AI Content Systems', icon: '🧠', description: 'Strategic AI frameworks that generate high-converting content at scale while maintaining brand voice consistency.' },
              { title: 'Conversion Copywriting', icon: '✍️', description: 'Persuasive, data-driven copy for websites, landing pages, and sales funnels that turns visitors into customers.' },
              { title: 'Digital Marketing', icon: '📊', description: 'Full-funnel marketing strategies that integrate SEO, paid ads, email sequences, and social media for maximum ROI.' },
              { title: 'Social Growth', icon: '🚀', description: 'Platform-specific content strategies and community management that build authentic engagement and brand advocates.' }
            ].map((service, index) => (
              <motion.div
                key={index}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
                className="bg-gradient-to-br from-gray-900/50 to-black/50 border border-purple-900/20 rounded-2xl p-8 hover:border-cyan-500/30 transition-all group"
              >
                <div className="text-5xl mb-4 group-hover:text-cyan-300 transition-colors">
                  {service.icon}
                </div>
                <h3 className="font-poppins text-2xl font-bold mb-3 group-hover:text-cyan-300 transition-colors">
                  {service.title}
                </h3>
                <p className="text-gray-300 leading-relaxed">
                  {service.description}
                </p>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Value Proposition Section */}
      <section className="py-24 bg-gradient-to-b from-black to-purple-900/10">
        <div className="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row items-center gap-16">
          <div className="lg:w-1/2">
            <motion.div
              initial={{ opacity: 0, x: -50 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.7 }}
              className="space-y-6"
            >
              <h2 className="font-poppins text-4xl md:text-5xl font-bold">
                We Don't Just <span className="text-cyan-300">Write</span> - <br />
                We <span className="bg-gradient-to-r from-cyan-300 to-purple-400 bg-clip-text text-transparent">Build Systems</span>
              </h2>
              <p className="text-xl text-gray-300">
                We build online presence, create marketing systems, and help brands scale with strategies that actually convert. Our approach combines human creativity with AI efficiency to deliver measurable results.
              </p>
              <div className="flex flex-wrap gap-4">
                <div className="bg-black/30 border border-cyan-500/30 rounded-xl p-4 min-w-[150px]">
                  <div className="text-3xl font-bold text-cyan-300">85%</div>
                  <div className="text-gray-300">Avg. Conversion Increase</div>
                </div>
                <div className="bg-black/30 border border-purple-500/30 rounded-xl p-4 min-w-[150px]">
                  <div className="text-3xl font-bold text-purple-400">70%</div>
                  <div className="text-gray-300">Time Saved on Content</div>
                </div>
              </div>
            </motion.div>
          </div>
          
          <div className="lg:w-1/2 h-[400px] bg-gray-900 rounded-2xl overflow-hidden border-2 border-purple-500/20 relative">
            <div className="absolute inset-0 bg-gradient-to-br from-cyan-500/10 to-purple-500/10 animate-pulse" />
            <div className="absolute inset-4 bg-black rounded-xl overflow-hidden">
              <div className="grid grid-cols-3 gap-2 p-4 h-full">
                {Array.from({ length: 9 }).map((_, i) => (
                  <div 
                    key={i} 
                    className={`rounded-lg ${i % 2 === 0 ? 'bg-cyan-500/20' : 'bg-purple-500/20'} animate-pulse`}
                  />
                ))}
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Content Craft Section */}
      <section className="py-24 bg-black/50">
        <div className="max-w-7xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              Our <span className="text-purple-400">Content Craft</span>
            </h2>
            <p className="text-xl text-gray-300 max-w-3xl mx-auto">
              We create compelling content for every digital touchpoint
            </p>
          </motion.div>
          
          <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
            {[
              'Website Copy', 
              'Social Media', 
              'Ad Campaigns', 
              'Email Sequences',
              'Brand Messaging',
              'Sales Funnels',
              'SEO Content',
              'AI Assets',
              'Video Scripts',
              'Digital Campaigns'
            ].map((item, index) => (
              <motion.div
                key={index}
                initial={{ opacity: 0, scale: 0.9 }}
                whileInView={{ opacity: 1, scale: 1 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.05 }}
                className="bg-gradient-to-br from-gray-900 to-black border border-purple-900/30 rounded-xl p-6 text-center hover:border-cyan-500/30 transition-all cursor-pointer group"
              >
                <div className="text-4xl mb-4 group-hover:text-cyan-300 transition-colors">
                  {index % 2 === 0 ? '✨' : '🚀'}
                </div>
                <h3 className="font-poppins font-semibold text-lg group-hover:text-white transition-colors">
                  {item}
                </h3>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Specialized Services Section */}
      <section className="py-24 bg-gradient-to-b from-purple-900/5 to-black">
        <div className="max-w-7xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              Beyond <span className="text-cyan-300">the Core</span>
            </h2>
            <p className="text-xl text-gray-300 max-w-3xl mx-auto">
              Specialized solutions for unique business challenges
            </p>
          </motion.div>
          
          <div className="max-w-4xl mx-auto space-y-6">
            {specializedServices.map((service, index) => (
              <motion.div
                key={index}
                initial={{ opacity: 0, x: -20 }}
                whileInView={{ opacity: 1, x: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
                className={`border ${expandedService === index ? 'border-cyan-500 bg-black/30' : 'border-purple-900/30'} rounded-xl overflow-hidden`}
              >
                <button
                  onClick={() => setExpandedService(expandedService === index ? null : index)}
                  className="w-full p-6 flex items-center justify-between text-left font-poppins font-semibold text-lg hover:bg-black/20 transition-colors"
                >
                  <div className="flex items-center space-x-4">
                    <div className="text-2xl">{service.icon}</div>
                    <span>{service.title}</span>
                  </div>
                  <motion.div
                    animate={{ rotate: expandedService === index ? 180 : 0 }}
                    transition={{ duration: 0.3 }}
                  >
                    <ChevronDown size={24} className="text-cyan-300" />
                  </motion.div>
                </button>
                {expandedService === index && (
                  <motion.div
                    initial={{ height: 0, opacity: 0 }}
                    animate={{ height: "auto", opacity: 1 }}
                    transition={{ duration: 0.3 }}
                    className="px-6 pb-6 pt-2 text-gray-300 leading-relaxed"
                  >
                    {service.description}
                  </motion.div>
                )}
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Mission Section */}
      <section className="py-24 bg-gradient-to-r from-purple-900/20 to-cyan-900/10">
        <div className="max-w-4xl mx-auto px-4 text-center">
          <motion.div
            initial={{ opacity: 0 }}
            whileInView={{ opacity: 1 }}
            viewport={{ once: true }}
            className="space-y-8"
          >
            <div className="inline-block px-6 py-3 bg-black/30 backdrop-blur-sm rounded-full border border-cyan-500/20">
              <span className="font-poppins font-bold text-cyan-300">WHY YSC?</span>
            </div>
            
            <h2 className="font-poppins text-4xl md:text-5xl font-bold">
              Everything we do is focused on one thing:
            </h2>
            
            <p className="text-2xl text-gray-300 max-w-3xl mx-auto">
              Helping brands grow faster with smart content, strong digital presence, and powerful AI tools
            </p>
          </motion.div>
        </div>
      </section>

      {/* Process Section */}
      <section className="py-24 bg-black/50">
        <div className="max-w-7xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              Our <span className="text-purple-400">Proven Process</span>
            </h2>
            <p className="text-xl text-gray-300 max-w-3xl mx-auto">
              A streamlined workflow for consistent, high-impact results
            </p>
          </motion.div>
          
          <div className="grid grid-cols-1 md:grid-cols-4 gap-8">
            {[
              { step: 1, title: 'Strategy', description: 'Deep research into your market, audience, and competitors to build a data-driven foundation' },
              { step: 2, title: 'Creation', description: 'Strategic content development using AI-enhanced workflows and human expertise' },
              { step: 3, title: 'Optimization', description: 'Continuous testing and refinement of content and systems for maximum performance' },
              { step: 4, title: 'Scale', description: 'Expansion of successful strategies across new channels and audiences' }
            ].map((phase, index) => (
              <motion.div
                key={index}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
                className="relative group"
              >
                <div className="absolute -inset-4 bg-gradient-to-r from-cyan-500/5 to-purple-500/5 rounded-2xl blur-xl group-hover:from-cyan-500/10 group-hover:to-purple-500/10 transition-all" />
                <div className="relative bg-gradient-to-br from-gray-900/50 to-black/50 border border-purple-900/20 rounded-2xl p-8 text-center h-full flex flex-col justify-between">
                  <div>
                    <div className="w-16 h-16 rounded-full bg-cyan-500/10 border-2 border-cyan-500 flex items-center justify-center text-cyan-300 font-bold text-xl mx-auto mb-6">
                      {phase.step}
                    </div>
                    <h3 className="font-poppins text-2xl font-bold mb-4 group-hover:text-cyan-300 transition-colors">
                      {phase.title}
                    </h3>
                    <p className="text-gray-300">
                      {phase.description}
                    </p>
                  </div>
                  {index < 3 && (
                    <div className="hidden md:block absolute right-0 top-1/2 w-8 h-px bg-gradient-to-r from-purple-500 to-transparent transform translate-x-full" />
                  )}
                </div>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Portfolio Section */}
      <section ref={sections.portfolio} className="py-24 bg-gradient-to-b from-black to-purple-900/10">
        <div className="max-w-7xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-16"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              Our <span className="text-cyan-300">Portfolio</span>
            </h2>
            <p className="text-xl text-gray-300 max-w-3xl mx-auto">
              Real results for real businesses
            </p>
          </motion.div>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            {portfolioItems.map((item, index) => (
              <motion.div
                key={item.id}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
                className="bg-gradient-to-br from-gray-900/50 to-black/50 border border-purple-900/20 rounded-2xl overflow-hidden hover:border-cyan-500/30 transition-all group"
              >
                <div className="h-48 bg-gradient-to-br from-cyan-900 to-purple-900 relative overflow-hidden">
                  <div className="absolute inset-0 bg-gradient-to-r from-cyan-500/10 to-purple-500/10 animate-pulse" />
                  <div className="absolute -bottom-10 -right-10 w-40 h-40 bg-cyan-500 rounded-full filter blur-3xl opacity-20 group-hover:opacity-30 transition-opacity" />
                </div>
                <div className="p-6">
                  <div className="flex items-center mb-4">
                    <span className="text-2xl mr-3 animate-pulse">📊</span>
                    <h3 className="font-poppins font-bold text-xl group-hover:text-cyan-300 transition-colors">
                      {item.title}
                    </h3>
                  </div>
                  <span className="text-purple-400 font-medium mb-3 block">{item.category}</span>
                  <p className="text-gray-300 mb-4">
                    {item.description}
                  </p>
                  <button className="text-cyan-300 font-medium flex items-center hover:text-cyan-200 transition-colors">
                    View Case Study <ChevronDown className="ml-2" size={16} />
                  </button>
                </div>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* About Section */}
      <section ref={sections.about} className="py-24 bg-black/50 border-y border-purple-900/30">
        <div className="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row items-center gap-16">
          <div className="lg:w-1/2 space-y-8">
            <motion.div
              initial={{ opacity: 0, x: -50 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true }}
              transition={{ duration: 0.7 }}
            >
              <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-8">
                About <span className="text-purple-400">YouSaidCopy</span>
              </h2>
              
              <div className="space-y-6">
                <p className="text-xl text-gray-300 leading-relaxed">
                  I don't just write content — I build online presence, create marketing systems, and help brands scale with strategies that actually convert.
                </p>
                <p className="text-xl text-gray-300 leading-relaxed">
                  My work is simple: I build content, systems, and strategies that save time, increase reach, and make businesses look professional and consistent online.
                </p>
                
                <div className="bg-black/30 border border-cyan-500/20 rounded-xl p-6">
                  <div className="flex items-start">
                    <CheckCircle className="text-cyan-300 mt-1 flex-shrink-0" size={24} />
                    <p className="ml-4 text-gray-300">
                      Founded in 2023 with a mission to bridge the gap between AI capabilities and human creativity in marketing
                    </p>
                  </div>
                </div>
              </div>
            </motion.div>
          </div>
          
          <div className="lg:w-1/2 flex flex-col items-center">
            <motion.div
              initial={{ opacity: 0, scale: 0.9 }}
              whileInView={{ opacity: 1, scale: 1 }}
              viewport={{ once: true }}
              transition={{ delay: 0.3 }}
              className="w-80 h-80 bg-gradient-to-br from-cyan-900 to-purple-900 rounded-2xl overflow-hidden relative border-2 border-purple-500/30"
            >
              <div className="absolute inset-0 bg-gradient-to-r from-cyan-500/10 to-purple-500/10 animate-pulse" />
              <div className="absolute inset-4 bg-black rounded-xl flex flex-col items-center justify-center p-6 text-center">
                <div className="text-7xl mb-4 animate-pulse">🤖</div>
                <h3 className="font-poppins font-bold text-2xl mb-2">Meet Our AI Co-Pilot</h3>
                <p className="text-gray-300">
                  Our proprietary AI systems work alongside human experts to deliver exceptional results at scale
                </p>
              </div>
            </motion.div>
            
            <motion.div
              initial={{ opacity: 0, y: 20 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true }}
              transition={{ delay: 0.5 }}
              className="mt-8 text-center"
            >
              <div className="inline-block px-6 py-3 bg-gradient-to-r from-purple-900 to-cyan-900/20 rounded-full backdrop-blur-sm">
                <span className="font-medium text-purple-300">100% Satisfaction Guarantee</span>
              </div>
            </motion.div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section ref={sections.contact} className="py-24 bg-gradient-to-br from-black to-purple-900/20">
        <div className="max-w-4xl mx-auto px-4">
          <motion.div 
            initial={{ opacity: 0, y: 30 }}
            whileInView={{ opacity: 1, y: 0 }}
            viewport={{ once: true }}
            className="text-center mb-12"
          >
            <h2 className="font-poppins text-4xl md:text-5xl font-bold mb-6">
              Let's <span className="text-cyan-300">Build</span> Together
            </h2>
            <p className="text-xl text-gray-300">
              Get a free consultation and discover how we can transform your digital presence
            </p>
          </motion.div>
          
          {formStatus.message && (
            <motion.div
              initial={{ opacity: 0, y: -20 }}
              animate={{ opacity: 1, y: 0 }}
              className={`mb-8 p-4 rounded-lg flex items-center ${
                formStatus.success 
                  ? 'bg-green-900/30 border border-green-500/30 text-green-300' 
                  : 'bg-red-900/30 border border-red-500/30 text-red-300'
              }`}
            >
              {formStatus.success ? (
                <CheckCircle size={24} className="mr-3 flex-shrink-0" />
              ) : (
                <AlertCircle size={24} className="mr-3 flex-shrink-0" />
              )}
              <span>{formStatus.message}</span>
            </motion.div>
          )}
          
          <motion.form
            initial={{ opacity: 0 }}
            whileInView={{ opacity: 1 }}
            viewport={{ once: true }}
            onSubmit={handleSubmit}
            className="space-y-6"
          >
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label htmlFor="name" className="block text-lg mb-2 ml-1">Name</label>
                <input
                  id="name"
                  type="text"
                  value={formData.name}
                  onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                  className={`w-full bg-black/30 border ${
                    formErrors.name ? 'border-red-500' : 'border-purple-900/30'
                  } rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-cyan-500 transition-all`}
                  placeholder="Your name"
                />
                {formErrors.name && <p className="text-red-400 text-sm mt-1">{formErrors.name}</p>}
              </div>
              
              <div>
                <label htmlFor="email" className="block text-lg mb-2 ml-1">Email</label>
                <input
                  id="email"
                  type="email"
                  value={formData.email}
                  onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                  className={`w-full bg-black/30 border ${
                    formErrors.email ? 'border-red-500' : 'border-purple-900/30'
                  } rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-cyan-500 transition-all`}
                  placeholder="your.email@example.com"
                />
                {formErrors.email && <p className="text-red-400 text-sm mt-1">{formErrors.email}</p>}
              </div>
            </div>
            
            <div>
              <label htmlFor="subject" className="block text-lg mb-2 ml-1">Subject</label>
              <input
                id="subject"
                type="text"
                value={formData.subject}
                onChange={(e) => setFormData({ ...formData, subject: e.target.value })}
                className={`w-full bg-black/30 border ${
                  formErrors.subject ? 'border-red-500' : 'border-purple-900/30'
                } rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-cyan-500 transition-all`}
                placeholder="How can we help you?"
              />
              {formErrors.subject && <p className="text-red-400 text-sm mt-1">{formErrors.subject}</p>}
            </div>
            
            <div>
              <label htmlFor="message" className="block text-lg mb-2 ml-1">Message</label>
              <textarea
                id="message"
                rows="5"
                value={formData.message}
                onChange={(e) => setFormData({ ...formData, message: e.target.value })}
                className={`w-full bg-black/30 border ${
                  formErrors.message ? 'border-red-500' : 'border-purple-900/30'
                } rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-cyan-500 transition-all`}
                placeholder="Tell us about your project, goals, and timeline..."
              />
              {formErrors.message && <p className="text-red-400 text-sm mt-1">{formErrors.message}</p>}
            </div>
            
            <motion.button
              whileHover={{ scale: 1.02 }}
              whileTap={{ scale: 0.98 }}
              type="submit"
              className="w-full bg-gradient-to-r from-cyan-500 to-purple-500 text-black font-bold py-4 px-8 rounded-lg text-lg hover:from-cyan-400 hover:to-purple-400 transition-all shadow-lg hover:shadow-cyan-500/30 flex items-center justify-center"
            >
              <Send className="mr-2" size={20} />
              Send Message
            </motion.button>
          </motion.form>
          
          <div className="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
            {[ 
              { icon: Mail, text: 'hello@yousaidcopy.com', label: 'Email' },
              { icon: Phone, text: '+1 (555) 123-4567', label: 'Phone' },
              { icon: MapPin, text: 'San Francisco, CA', label: 'Location' }
            ].map((contact, index) => (
              <motion.div
                key={index}
                initial={{ opacity: 0, y: 20 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true }}
                transition={{ delay: index * 0.1 }}
                className="p-6 bg-black/30 border border-purple-900/20 rounded-xl hover:border-cyan-500/30 transition-all"
              >
                <div className="text-cyan-300 mb-4 mx-auto">
                  <contact.icon size={32} />
                </div>
                <h3 className="font-poppins font-bold text-lg mb-2">{contact.label}</h3>
                <p className="text-gray-300">{contact.text}</p>
              </motion.div>
            ))}
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="py-12 bg-black border-t border-purple-900/30">
        <div className="max-w-7xl mx-auto px-4">
          <div className="flex flex-col md:flex-row justify-between items-center">
            <div className="text-center md:text-left mb-8 md:mb-0">
              <div className="font-poppins font-bold text-2xl text-cyan-300">
                YouSaidCopy
                <span className="text-purple-400">.</span>
              </div>
              <p className="text-gray-400 mt-2 max-w-md">
                Building digital empires with smart content and AI-powered marketing systems
              </p>
            </div>
            
            <div className="flex space-x-6">
              {['LinkedIn', 'Twitter', 'Instagram', 'Dribbble'].map((social) => (
                <motion.button
                  key={social}
                  whileHover={{ y: -3, scale: 1.1 }}
                  whileTap={{ scale: 0.95 }}
                  className="w-12 h-12 rounded-full bg-gradient-to-br from-purple-900 to-cyan-900/20 border border-purple-900/30 flex items-center justify-center text-purple-300 hover:border-cyan-500/30 transition-all"
                >
                  {social.charAt(0)}
                </motion.button>
              ))}
            </div>
          </div>
          
          <div className="mt-12 pt-8 border-t border-purple-900/30 text-center text-gray-500 text-sm">
            <p>© {new Date().getFullYear()} YouSaidCopy. All rights reserved. Crafted with ❤️ and AI</p>
          </div>
        </div>
      </footer>

      {/* Back to Top Button */}
      <motion.button
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 0.7, y: 0 }}
        whileHover={{ opacity: 1 }}
        className="fixed bottom-8 right-8 w-12 h-12 rounded-full bg-gradient-to-br from-cyan-600 to-purple-600 text-black flex items-center justify-center shadow-lg z-40"
        onClick={() => window.scrollTo({ top: 0, behavior: 'smooth' })}
      >
        <ChevronDown size={24} className="transform rotate-180" />
      </motion.button>
    </div>
  );
};

export default App;

