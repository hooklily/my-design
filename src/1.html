import React, { useState, useEffect } from 'react';
import { Copy, Check, Filter } from 'lucide-react';

// --- 样式数据字典 (22种精选风格) ---
const STYLES_DATA = [
  {
    id: 'neo-brutalism',
    category: '现代与极简',
    title: '新粗野风',
    englishTitle: 'Neo-Brutalism',
    description: '放弃柔和与精致，使用高对比色彩、粗重的黑色描边、不加模糊的纯色硬阴影，带有复古海报的反叛美学。',
    prompt: 'Design a highly legible presentation slide in Neo-Brutalism style. Use high-contrast primary colors (vivid yellow, pure blue, or red), thick raw black outlines, bold oversized sans-serif typography, and solid flat hard drop shadows without blur. No gradients, stark and unpolished retro-web aesthetic.'
  },
  {
    id: 'glassmorphism',
    category: '现代极简',
    title: '玻璃拟物化',
    englishTitle: 'Glassmorphism',
    description: '背景模糊、磨砂玻璃质感、半透明悬浮层级，通常配以色彩斑斓或柔和的网格渐变背景。',
    prompt: 'Create a UI design or slide using Glassmorphism style. Feature frosted glass effects, translucent panels with background blur (backdrop-filter), subtle white or light borders, and floating elements over a vibrant, smooth multi-color mesh gradient background. Keep typography clean and modern.'
  },
  {
    id: 'neumorphism',
    category: '现代极简',
    title: '新拟态',
    englishTitle: 'Neumorphism',
    description: '通过类似浮雕或凹陷的软阴影打造物理质感，极简同色系（通常是灰白或浅色），靠微妙的亮暗光影区分层级。',
    prompt: 'Design an interface or slide using Neumorphism (Soft UI) style. Use a monochromatic color palette (like soft off-white or light gray). Elements should look extruded from the background using subtle, smooth drop shadows (one light, one dark) to create a soft, plastic-like 3D embossed or debossed effect. Minimalist and clean.'
  },
  {
    id: 'claymorphism',
    category: '现代极简',
    title: '黏土拟物风',
    englishTitle: 'Claymorphism',
    description: '柔软的3D蓬松感，带有双重内阴影，明亮柔和的色彩，像充气气球或黏土，亲和力极强。',
    prompt: 'Create an illustration or layout in Claymorphism style. Elements should look like soft, fluffy 3D clay or inflated balloons. Use pastel, bright, and friendly colors. Apply thick inner shadows (one light, one dark) to create soft depth. Rounded corners everywhere, extremely approachable and playful.'
  },
  {
    id: 'minimalist-3d',
    category: '现代极简',
    title: '极简 3D',
    englishTitle: 'Minimalist 3D',
    description: '现代大厂偏爱的光滑塑料质感、抽象几何体组合，柔和的全局光照。',
    prompt: 'Generate a 3D minimalist illustration suitable for a modern tech presentation. Use abstract geometric shapes (spheres, cylinders, cubes) with a smooth, matte plastic or clay material. Soft global illumination, clean studio lighting, pastel or brand-friendly color palette, ample negative space.'
  },
  {
    id: 'swiss',
    category: '现代极简',
    title: '瑞士国际主义',
    englishTitle: 'Swiss Style',
    description: '极其严谨的网格系统、大面积留白、左对齐排版、超大无衬线字体，极度理性与清晰。',
    prompt: 'Design a slide layout following the Swiss Style (International Typographic Style). Strict mathematical grid system, stark asymmetry, large scale sans-serif typography (like Helvetica), flush left and ragged right text. Extreme minimalism, large areas of negative space, highly objective and readable.'
  },
  {
    id: 'memphis',
    category: '复古怀旧',
    title: '孟菲斯设计',
    englishTitle: 'Memphis Design',
    description: '80年代的标志性风格，波浪线与几何碎块、无序排列、对比强烈的粉彩与亮色。',
    prompt: 'Create a design using 1980s Memphis Design style. Incorporate scattered abstract geometric shapes (triangles, squiggles, circles, dots). Use a bold, contrasting color palette of pastels mixed with bright neons (pink, teal, yellow). Chaotic but balanced composition, playful and retro.'
  },
  {
    id: 'pop-art',
    category: '复古怀旧',
    title: '波普艺术',
    englishTitle: 'Pop Art',
    description: '带有半调网格 (Ben-Day dots)、粗黑轮廓线、高饱和对比度的漫画风格（安迪·沃霍尔、罗伊·利希滕斯坦风格）。',
    prompt: 'Design a graphic in classic Pop Art style reminiscent of Roy Lichtenstein or Andy Warhol. Use high-contrast, fully saturated primary colors. Incorporate thick black comic-book style outlines and visible Ben-Day dots (halftone patterns) for shading. Bold, vintage, and commercial.'
  },
  {
    id: 'vaporwave',
    category: '复古怀旧',
    title: '蒸汽波',
    englishTitle: 'Vaporwave',
    description: '粉紫色调、80年代早期计算机元素、希腊古典雕塑、棕榈树与透视网格线，具有复古超现实感。',
    prompt: 'Generate an aesthetic Vaporwave style artwork. Use a color palette of neon pink, cyan, and purple. Include elements like early 90s Windows UI, classical Greek marble statues, palm trees, and a glowing neon perspective grid at the bottom. Surreal, nostalgic, glitchy lo-fi atmosphere.'
  },
  {
    id: 'y2k',
    category: '复古怀旧',
    title: '千禧风 (Y2K)',
    englishTitle: 'Y2K Aesthetic',
    description: '2000年初期的金属感、全息渐变、星星图形、反光材质，带有早期的乐观未来感。',
    prompt: 'Create a design in Y2K aesthetic style (early 2000s). Feature metallic silver and chrome textures, holographic gradients, 3D blob shapes, and futuristic tribal or star icons. The mood should be optimistic, cyber-pop, and futuristic but retro.'
  },
  {
    id: 'pixel-art',
    category: '复古怀旧',
    title: '复古像素风',
    englishTitle: 'Retro Pixel Art',
    description: '8-bit 或 16-bit 游戏机质感，颗粒分明的边缘，鲜明的色块。',
    prompt: 'Create a scene in highly detailed Retro Pixel Art style (16-bit era). Distinct blocky pixels, no anti-aliasing. Use a limited, vibrant color palette. Evoke a nostalgic retro arcade or SNES video game feeling.'
  },
  {
    id: 'frutiger-aero',
    category: '复古怀旧',
    title: '弗鲁提格航空',
    englishTitle: 'Frutiger Aero',
    description: 'Vista/Win7时期的典型风格：拟物化高光、自然(草地/水滴)与科技结合、极光效果、清透玻璃感。',
    prompt: 'Design an interface or graphic in Frutiger Aero aesthetic (mid-2000s to early 2010s). Feature glossy, skeumorphic high-gloss textures, aero glass transparency, water droplets, lens flares, and vibrant nature motifs (green grass, blue skies, auroras) combined with sleek technology.'
  },
  {
    id: 'art-deco',
    category: '复古怀旧',
    title: '装饰艺术',
    englishTitle: 'Art Deco',
    description: '1920年代的奢华感，对称几何、阶梯状轮廓、标志性的黑金配色。',
    prompt: 'Create a design in 1920s Art Deco style. Focus on strict geometric symmetry, streamlined shapes, chevron patterns, and stepped forms. Use a luxurious color palette of deep black, rich gold, and metallic silver. Elegant, opulent, and vintage Gatsby aesthetic.'
  },
  {
    id: 'cyberpunk',
    category: '科技潮流',
    title: '赛博朋克',
    englishTitle: 'Cyberpunk',
    description: '暗黑背景、霓虹灯发光效果（荧光粉、青色）、高科技低生活、全息投影与故障艺术。',
    prompt: 'Generate a layout or graphic in Cyberpunk style. Dark, gritty background with bright neon lighting (cyan, magenta, acid green). Include high-tech HUD elements, glowing grids, holographic overlays, and digital glitch artifacts. Dystopian, futuristic sci-fi vibe.'
  },
  {
    id: 'synthwave',
    category: '科技潮流',
    title: '合成器波',
    englishTitle: 'Synthwave / Outrun',
    description: '80年代街机赛车感，标志性的暗色霓虹网格、发光的夕阳与山脉。',
    prompt: 'Create an Outrun / Synthwave aesthetic design. Focus on an 80s retro-futuristic look with a glowing neon wireframe grid stretching into the horizon, a large glowing sunset with horizontal cuts, and dark purple/black background. Neon magenta and cyan accents.'
  },
  {
    id: 'acid-graphics',
    category: '科技潮流',
    title: '酸性设计',
    englishTitle: 'Acid Graphics',
    description: '液态金属、迷幻扭曲排版、高反差荧光色、反乌托邦式的潮流先锋。',
    prompt: 'Design a graphic in Acid Graphics style. Use highly distorted, fluid, melting typography. Incorporate liquid chrome/metallic 3D blobs, high-contrast psychedelic colors (neon green, black, chrome), and futuristic dystopian tribal elements. Trendy, chaotic, and edgy Y2K revival.'
  },
  {
    id: 'holographic',
    category: '科技潮流',
    title: '全息镭射风',
    englishTitle: 'Holographic',
    description: '类似CD背面的流光溢彩，液态渐变、幻彩金属光泽，充满梦幻感。',
    prompt: 'Create a background or UI element using Holographic / Iridescent style. Use fluid, flowing, liquid-like gradients that blend soft pastels with metallic sheen (pink, purple, cyan, silver). Evoke the light-reflecting surface of a CD or a soap bubble. Dreamy and futuristic.'
  },
  {
    id: 'corporate-memphis',
    category: '商业插画',
    title: '大厂扁平风',
    englishTitle: 'Alegria / Corporate Memphis',
    description: '扁平矢量人物，夸张的粗壮四肢（通常头部较小），蓝/紫/黄等非自然肤色，科技公司最爱。',
    prompt: 'Generate a flat vector illustration in Corporate Memphis (Alegria) style. Feature human figures with wildly exaggerated proportions (oversized limbs, small heads) in dynamic, joyful poses. Use non-representational skin tones (blue, purple, orange) and flat, geometric shapes. Clean, friendly, tech-startup vibe.'
  },
  {
    id: 'isometric',
    category: '商业插画',
    title: '等距视角',
    englishTitle: 'Isometric Design',
    description: '2.5D 上帝视角，无透视形变，非常适合展示业务流程、城市结构或立体数据面板。',
    prompt: 'Create an illustration using strict Isometric Projection (2.5D, no perspective distortion). Design a miniature world, building, or flowchart. Clean vector style, distinct lighting to separate top, left, and right planes of objects. Highly structured and technical.'
  },
  {
    id: 'skeuomorphism',
    category: '商业插画',
    title: '经典拟物化',
    englishTitle: 'Skeuomorphism',
    description: '极度逼真的现实材质还原（如皮革纹理、木纹、缝线、金属拉丝），细节极其丰富的阴影与高光。',
    prompt: 'Design an interface element in classic Skeuomorphism style. It should look ultra-realistic, mimicking physical real-world materials (e.g., stitched leather, brushed metal, or polished wood). Include highly detailed specular highlights, deep shadows, and tactile textures.'
  },
  {
    id: 'paper-cutout',
    category: '商业插画',
    title: '纸雕风',
    englishTitle: 'Paper Cutout',
    description: '层叠的剪纸效果、明显的层级阴影，具有手工制作的童话感和工艺感。',
    prompt: 'Create an illustration in Paper Cutout style. Use distinct layers of flat colored shapes with deep, sharp drop shadows to simulate stacked sheets of colored paper. The composition should look like a physical, handcrafted 3D diorama. Warm, textured, and storytelling vibe.'
  },
  {
    id: 'grunge',
    category: '商业插画',
    title: '做旧摇滚风',
    englishTitle: 'Grunge / Distressed',
    description: '斑驳纹理、撕裂的纸张边缘、无序排版、暗黑且带有破坏感的街头美学。',
    prompt: 'Design a slide layout in Grunge aesthetic. Use distressed, dirty textures (scratches, halftone noise, ripped paper edges). Messy, overlapping composition with typewriter or distressed stencil fonts. Dark, moody, rebellious, and raw street style.'
  }
];

// --- 工具函数：复制到剪贴板 (兼容 iFrame) ---
const copyToClipboard = (text, onSuccess, onError) => {
  const textArea = document.createElement("textarea");
  textArea.value = text;
  // 隐藏文本域，防止页面滚动
  textArea.style.position = "fixed";
  textArea.style.left = "-999999px";
  textArea.style.top = "-999999px";
  document.body.appendChild(textArea);
  textArea.focus();
  textArea.select();

  try {
    const successful = document.execCommand('copy');
    if (successful) {
      onSuccess();
    } else {
      onError();
    }
  } catch (err) {
    console.error('Fallback: Oops, unable to copy', err);
    onError();
  }
  document.body.removeChild(textArea);
};

// --- UI 组件：Toast 提示 ---
const Toast = ({ message, show }) => (
  <div className={`fixed bottom-5 left-1/2 transform -translate-x-1/2 bg-gray-900 text-white px-4 py-2 rounded-full shadow-lg transition-all duration-300 z-50 flex items-center gap-2 ${show ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4 pointer-events-none'}`}>
    <Check size={16} className="text-green-400" />
    <span className="text-sm font-medium">{message}</span>
  </div>
);

// --- 视觉呈现组件：通过 CSS 绘制各种风格 ---
const StyleVisual = ({ id }) => {
  const baseStyle = "w-full h-48 rounded-t-xl relative overflow-hidden flex items-center justify-center p-4 transition-transform duration-300 group-hover:scale-105 origin-bottom";

  switch (id) {
    case 'neo-brutalism':
      return (
        <div className={`${baseStyle} bg-[#ffde59]`}>
          <div className="bg-white border-[4px] border-black p-4 font-bold text-xl uppercase tracking-wider" style={{ boxShadow: '8px 8px 0px 0px rgba(0,0,0,1)' }}>
            Submit
          </div>
        </div>
      );
    case 'glassmorphism':
      return (
        <div className={`${baseStyle} bg-gradient-to-br from-purple-500 via-pink-500 to-red-500`}>
          <div className="w-2/3 h-2/3 bg-white/20 backdrop-blur-md border border-white/40 rounded-xl shadow-[0_8px_32px_0_rgba(31,38,135,0.37)] flex items-center justify-center">
            <div className="w-12 h-12 bg-white/40 rounded-full blur-sm"></div>
          </div>
        </div>
      );
    case 'neumorphism':
      return (
        <div className={`${baseStyle} bg-[#e0e5ec]`}>
          <div className="w-24 h-24 rounded-full flex items-center justify-center text-gray-500 font-bold"
               style={{ boxShadow: '9px 9px 16px rgb(163,177,198,0.6), -9px -9px 16px rgba(255,255,255, 0.5)' }}>
            Soft
          </div>
        </div>
      );
    case 'claymorphism':
      return (
        <div className={`${baseStyle} bg-[#f0f4f8]`}>
          <div className="w-32 h-20 bg-[#ff9b9b] rounded-3xl"
               style={{ boxShadow: 'inset -8px -8px 16px rgba(0,0,0,0.15), inset 8px 8px 16px rgba(255,255,255,0.8), 8px 10px 20px rgba(255,155,155,0.4)' }}>
          </div>
        </div>
      );
    case 'minimalist-3d':
      return (
        <div className={`${baseStyle} bg-[#f5f5f7]`}>
          {/* 使用渐变模拟3D圆柱体和球体 */}
          <div className="w-16 h-16 rounded-full bg-gradient-to-br from-blue-200 to-blue-500 absolute ml-16 mb-8 shadow-lg"></div>
          <div className="w-20 h-24 rounded-xl bg-gradient-to-br from-gray-100 to-gray-300 shadow-xl border border-white"></div>
        </div>
      );
    case 'swiss':
      return (
        <div className={`${baseStyle} bg-[#ee352e] flex-col items-start justify-end p-6`}>
          <div className="absolute top-0 left-0 w-full h-full" style={{ backgroundImage: 'linear-gradient(rgba(0,0,0,0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(0,0,0,0.1) 1px, transparent 1px)', backgroundSize: '20px 20px' }}></div>
          <h1 className="text-white text-4xl font-black tracking-tighter leading-none relative z-10 font-sans" style={{fontFamily: 'Helvetica, Arial, sans-serif'}}>Neue<br/>Helvetica</h1>
        </div>
      );
    case 'memphis':
      return (
        <div className={`${baseStyle} bg-[#f8f9fa] overflow-hidden`}>
          {/* 波浪线 */}
          <svg className="absolute w-12 h-12 text-[#ff4b4b] top-4 left-4" viewBox="0 0 100 100" fill="none" stroke="currentColor" strokeWidth="8"><path d="M10 50 Q 25 20, 50 50 T 90 50"/></svg>
          <div className="w-16 h-16 rounded-full bg-[#ffcc00] absolute top-10 right-8"></div>
          <div className="w-12 h-12 bg-[#00e5ff] absolute bottom-6 left-12 rotate-45 border-4 border-black"></div>
          <div className="w-full h-full absolute" style={{ backgroundImage: 'radial-gradient(black 15%, transparent 16%)', backgroundSize: '15px 15px', opacity: 0.1 }}></div>
        </div>
      );
    case 'pop-art':
      return (
        <div className={`${baseStyle} bg-[#00a2e8]`}>
           <div className="absolute w-full h-full" style={{ backgroundImage: 'radial-gradient(#000 20%, transparent 20%)', backgroundSize: '8px 8px', opacity: 0.3 }}></div>
           <div className="bg-[#fff200] border-4 border-black px-6 py-3 font-black text-2xl rotate-[-5deg] relative z-10" style={{boxShadow: '6px 6px 0px 0px #ed1c24'}}>
             POW!
           </div>
        </div>
      );
    case 'vaporwave':
      return (
        <div className={`${baseStyle} bg-gradient-to-b from-[#ff71ce] to-[#01cdfe] flex-col justify-end`}>
          <div className="w-[150%] h-1/2 bg-transparent" style={{ backgroundImage: 'linear-gradient(#fff 1px, transparent 1px), linear-gradient(90deg, #fff 1px, transparent 1px)', backgroundSize: '20px 20px', transform: 'perspective(100px) rotateX(60deg) translateY(10px)', borderTop: '2px solid #fff' }}></div>
          <div className="absolute top-6 font-serif text-white tracking-[0.3em] text-xl" style={{textShadow: '2px 2px #05ffa1'}}>A E S T H E T I C</div>
        </div>
      );
    case 'y2k':
      return (
        <div className={`${baseStyle} bg-gradient-to-r from-[#d0d0d0] via-[#ffffff] to-[#d0d0d0]`}>
           <div className="absolute w-full h-full mix-blend-color" style={{background: 'linear-gradient(45deg, #ff00ff, #00ffff)', opacity: 0.3}}></div>
           {/* 四芒星图标 */}
           <svg viewBox="0 0 24 24" fill="currentColor" className="w-20 h-20 text-gray-800 relative z-10" style={{ filter: 'drop-shadow(0px 0px 10px #00ffff)'}}>
             <path d="M12 0l1.5 8.5L22 10l-8.5 1.5L12 20l-1.5-8.5L2 10l8.5-1.5L12 0z"/>
           </svg>
        </div>
      );
    case 'pixel-art':
      return (
        <div className={`${baseStyle} bg-[#1a1c2c]`}>
          <div className="w-6 h-6 bg-[#f4f4f4]"
               style={{
                 boxShadow: '24px 0 #f4f4f4, 48px 0 #f4f4f4, 0 24px #f4f4f4, 24px 24px #94b0c2, 48px 24px #f4f4f4, 0 48px #f4f4f4, 24px 48px #f4f4f4, 48px 48px #f4f4f4',
                 transform: 'scale(1.5) translate(-16px, -16px)',
                 imageRendering: 'pixelated'
               }}>
          </div>
        </div>
      );
    case 'frutiger-aero':
      return (
        <div className={`${baseStyle} bg-gradient-to-b from-[#b2e1ff] to-[#4caf50]`}>
           <div className="w-24 h-12 rounded-full border border-white/50 relative overflow-hidden flex items-center justify-center text-white font-bold drop-shadow-md"
                style={{ background: 'linear-gradient(180deg, rgba(255,255,255,0.6) 0%, rgba(255,255,255,0.1) 50%, rgba(255,255,255,0.3) 100%)', boxShadow: 'inset 0px 2px 5px rgba(255,255,255,0.8), 0 4px 6px rgba(0,0,0,0.1)' }}>
             <div className="absolute top-0 w-[150%] h-1/2 bg-white/40 rounded-b-[100%]"></div>
             Start
           </div>
        </div>
      );
    case 'art-deco':
      return (
        <div className={`${baseStyle} bg-[#111111] flex items-center justify-center`}>
          <div className="border-[2px] border-[#d4af37] w-3/4 h-3/4 flex items-center justify-center relative p-2">
             <div className="border border-[#d4af37] w-full h-full flex items-center justify-center">
                 <div className="w-8 h-12 bg-[#d4af37] transform rotate-45"></div>
             </div>
          </div>
        </div>
      );
    case 'cyberpunk':
      return (
        <div className={`${baseStyle} bg-[#000000]`}>
           <div className="absolute w-full h-full" style={{ backgroundImage: 'linear-gradient(rgba(0,255,255,0.1) 1px, transparent 1px)', backgroundSize: '10px 10px' }}></div>
           <div className="text-transparent font-black tracking-widest text-3xl z-10 relative" style={{ WebkitTextStroke: '2px #fcee0a', textShadow: '0 0 10px #fcee0a, -3px 0 0 #00ffff, 3px 0 0 #ff00ff' }}>
             SYSTEM
           </div>
        </div>
      );
    case 'synthwave':
      return (
        <div className={`${baseStyle} bg-gradient-to-t from-[#20002c] to-[#cbb4d4] flex items-end justify-center overflow-hidden`}>
           {/* 夕阳 */}
           <div className="w-24 h-24 bg-gradient-to-b from-[#ffdf00] to-[#ff0080] rounded-full absolute bottom-4 shadow-[0_0_40px_#ff0080]">
             {/* 太阳切割线 */}
             <div className="w-full h-1 bg-[#20002c] absolute top-12"></div>
             <div className="w-full h-2 bg-[#20002c] absolute top-16"></div>
             <div className="w-full h-3 bg-[#20002c] absolute top-20"></div>
           </div>
           {/* 网格 */}
           <div className="w-[200%] h-16 bg-transparent absolute bottom-0 border-t border-[#00ffff]" style={{ backgroundImage: 'linear-gradient(90deg, #00ffff 1px, transparent 1px)', backgroundSize: '15px 15px', transform: 'perspective(50px) rotateX(60deg)', boxShadow: '0 -2px 10px #00ffff' }}></div>
        </div>
      );
    case 'acid-graphics':
      return (
        <div className={`${baseStyle} bg-black`}>
          <div className="w-32 h-20 bg-gradient-to-r from-[#ccff00] to-[#ff00ff] blur-md absolute opacity-50"></div>
          <div className="text-[#ccff00] font-bold text-4xl transform -skew-x-12 scale-y-150 z-10" style={{fontFamily: 'serif'}}>
            ACID
          </div>
        </div>
      );
    case 'holographic':
      return (
        <div className={`${baseStyle} overflow-hidden`}>
           <div className="absolute w-[200%] h-[200%] rounded-full opacity-80"
                style={{
                  background: 'radial-gradient(circle at 50% 50%, #ff7eb3, #ff758c, #ffd194, #70e1f5, #3f2b96)',
                  filter: 'blur(20px)',
                  animation: 'spin 10s linear infinite'
                }}></div>
           <style>{`@keyframes spin { 100% { transform: rotate(360deg); } }`}</style>
           <div className="z-10 bg-white/20 backdrop-blur-md px-6 py-2 rounded-full border border-white/50 text-white font-medium shadow-lg">Shine</div>
        </div>
      );
    case 'corporate-memphis':
      return (
        <div className={`${baseStyle} bg-[#fceec9] flex items-end justify-center`}>
          <div className="flex items-end mb-4">
            {/* 夸张的人体形状 */}
            <div className="w-8 h-20 bg-[#6d28d9] rounded-full origin-bottom rotate-[-20deg]"></div>
            <div className="w-16 h-24 bg-[#ff6b6b] rounded-t-[40px] z-10"></div>
            <div className="w-6 h-16 bg-[#00b4d8] rounded-full origin-bottom rotate-[30deg]"></div>
            <div className="w-5 h-5 bg-[#ffb703] rounded-full absolute top-10 left-1/2 transform -translate-x-1/2 z-20"></div>
          </div>
        </div>
      );
    case 'isometric':
      return (
        <div className={`${baseStyle} bg-[#e5e7eb]`}>
          <div className="relative w-16 h-16 transform -translate-y-4">
             {/* 2.5D 立方体 */}
             <div className="absolute w-16 h-16 bg-[#3b82f6] transform rotate-45 skew-x-[-15deg] skew-y-[-15deg] origin-bottom-left border border-white/20"></div>
             <div className="absolute w-16 h-8 bg-[#60a5fa] transform rotate-[-45deg] skew-x-[15deg] skew-y-[15deg] translate-x-8 translate-y-[-12px] border border-white/20"></div>
             <div className="absolute w-8 h-16 bg-[#2563eb] transform rotate-[45deg] skew-x-[-15deg] skew-y-[-15deg] translate-x-[32px] translate-y-[12px] border border-white/20"></div>
          </div>
        </div>
      );
    case 'skeuomorphism':
      return (
        <div className={`${baseStyle} bg-[#d1c4e9]`} style={{ backgroundImage: 'radial-gradient(circle, #e0e0e0 10%, #bdbdbd 100%)' }}>
          <div className="w-24 h-24 rounded-2xl bg-gradient-to-b from-[#e0e0e0] to-[#9e9e9e] flex items-center justify-center relative shadow-[0_10px_20px_rgba(0,0,0,0.4),_inset_0_2px_0_rgba(255,255,255,0.8),_inset_0_-2px_0_rgba(0,0,0,0.2)]">
            <div className="w-16 h-16 rounded-full bg-gradient-to-br from-[#9e9e9e] to-[#f5f5f5] shadow-[inset_0_4px_6px_rgba(0,0,0,0.3)] border border-gray-400"></div>
          </div>
        </div>
      );
    case 'paper-cutout':
      return (
        <div className={`${baseStyle} bg-[#ffecd2]`}>
          <div className="w-32 h-32 bg-[#fcb69f] rounded-full relative overflow-hidden shadow-[inset_0_8px_16px_rgba(0,0,0,0.3)]">
            <div className="absolute bottom-[-10px] left-[-10px] w-40 h-20 bg-[#ff9a9e] rounded-t-[50%] shadow-[0_-5px_15px_rgba(0,0,0,0.2)]"></div>
            <div className="absolute bottom-[-5px] right-[-10px] w-32 h-16 bg-[#fecfef] rounded-t-[50%] shadow-[0_-5px_15px_rgba(0,0,0,0.3)]"></div>
          </div>
        </div>
      );
    case 'grunge':
      return (
        <div className={`${baseStyle} bg-[#2c2c2c] overflow-hidden`}>
           <div className="absolute w-full h-full opacity-30 mix-blend-overlay" style={{backgroundImage: 'radial-gradient(rgba(0,0,0,0.8) 2px, transparent 2px), radial-gradient(rgba(255,255,255,0.5) 1px, transparent 1px)', backgroundSize: '12px 14px, 7px 9px'}}></div>
           <div className="bg-[#dfd8c8] text-black font-black uppercase tracking-tighter text-3xl px-2 rotate-[-3deg] border-2 border-black" style={{filter: 'contrast(1.5) grayscale(1)', boxShadow: '4px 4px 0 black', textShadow: '1px 1px 0 rgba(0,0,0,0.2)'}}>
             Riot
           </div>
        </div>
      );
    default:
      return <div className={`${baseStyle} bg-gray-200 text-gray-400`}>Visual Preview</div>;
  }
};

// --- 子组件：样式卡片 ---
const StyleCard = ({ data, onCopyClick }) => {
  return (
    <div className="bg-white dark:bg-gray-800 rounded-xl shadow-sm border border-gray-100 dark:border-gray-700 overflow-hidden flex flex-col transition-all duration-300 hover:shadow-xl group">
      {/* 视觉演示区 */}
      <div className="h-48 border-b border-gray-100 dark:border-gray-700 bg-gray-50 dark:bg-gray-900 relative">
        <StyleVisual id={data.id} />
        {/* 分类标签 */}
        <span className="absolute top-3 left-3 bg-white/90 dark:bg-black/80 backdrop-blur text-xs font-semibold px-2 py-1 rounded shadow-sm text-gray-700 dark:text-gray-300">
          {data.category}
        </span>
      </div>

      {/* 文本内容区 */}
      <div className="p-5 flex-1 flex flex-col">
        <h3 className="text-xl font-bold text-gray-900 dark:text-white mb-1">
          {data.title}
        </h3>
        <p className="text-xs text-gray-500 font-mono mb-3">{data.englishTitle}</p>
        
        <p className="text-sm text-gray-600 dark:text-gray-300 mb-4 flex-1">
          {data.description}
        </p>

        {/* Prompt 区 */}
        <div className="mt-auto relative bg-gray-50 dark:bg-gray-900 p-3 rounded-lg border border-gray-200 dark:border-gray-700">
          <div className="flex justify-between items-center mb-2">
            <span className="text-xs font-semibold text-indigo-600 dark:text-indigo-400">一键复制 Prompt：</span>
            <button 
              onClick={() => onCopyClick(data.prompt)}
              className="p-1.5 bg-indigo-50 dark:bg-indigo-900/30 text-indigo-600 dark:text-indigo-400 rounded-md hover:bg-indigo-100 dark:hover:bg-indigo-800 transition-colors flex items-center gap-1 group-hover:opacity-100 opacity-70"
              title="复制提示词"
            >
              <Copy size={14} />
              <span className="text-[10px] hidden sm:inline">复制</span>
            </button>
          </div>
          <p className="text-[11px] font-mono text-gray-700 dark:text-gray-400 leading-relaxed line-clamp-3 hover:line-clamp-none transition-all">
            {data.prompt}
          </p>
        </div>
      </div>
    </div>
  );
};

// --- 主应用组件 ---
export default function App() {
  const [activeCategory, setActiveCategory] = useState('All');
  const [toastConfig, setToastConfig] = useState({ show: false, message: '' });

  // 提取唯一分类
  const categories = ['All', ...Array.from(new Set(STYLES_DATA.map(s => s.category)))];

  // 过滤数据
  const filteredData = activeCategory === 'All' 
    ? STYLES_DATA 
    : STYLES_DATA.filter(s => s.category === activeCategory);

  // 触发 Toast
  const showToast = (message) => {
    setToastConfig({ show: true, message });
    setTimeout(() => {
      setToastConfig(prev => ({ ...prev, show: false }));
    }, 2500);
  };

  const handleCopy = (text) => {
    copyToClipboard(
      text, 
      () => showToast("Prompt 复制成功！快去试试吧。"), 
      () => showToast("复制失败，请手动选择文本复制。")
    );
  };

  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-900 text-gray-900 dark:text-gray-100 font-sans p-4 sm:p-8">
      {/* 头部区域 */}
      <header className="max-w-6xl mx-auto mb-10 text-center sm:text-left flex flex-col sm:flex-row justify-between items-center gap-6 mt-6">
        <div>
          <h1 className="text-3xl sm:text-4xl font-black tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-indigo-500 to-purple-600 mb-2">
            AI 设计风格 Playground
          </h1>
          <p className="text-gray-600 dark:text-gray-400 text-sm max-w-xl">
            收录 22 种常见的前端、UI 及 PPT 演示设计风格。直接预览视觉质感，一键复制专业 AI 提示词 (Prompt)，帮助你的 AI 画出精准风格。
          </p>
        </div>

        {/* 顶部数字统计 */}
        <div className="bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 px-6 py-3 rounded-2xl shadow-sm text-center">
          <div className="text-2xl font-black text-indigo-600 dark:text-indigo-400">{STYLES_DATA.length}</div>
          <div className="text-xs text-gray-500 font-medium">款式收录</div>
        </div>
      </header>

      {/* 筛选分类导航 */}
      <div className="max-w-6xl mx-auto mb-8">
        <div className="flex flex-wrap items-center gap-2 sm:gap-4 justify-center sm:justify-start">
          <div className="flex items-center text-gray-400 mr-2">
            <Filter size={18} className="mr-1" /> 
            <span className="text-sm font-medium">按类别筛选:</span>
          </div>
          {categories.map(cat => (
            <button
              key={cat}
              onClick={() => setActiveCategory(cat)}
              className={`px-4 py-2 rounded-full text-sm font-medium transition-colors duration-200 ${
                activeCategory === cat
                  ? 'bg-gray-900 text-white dark:bg-white dark:text-gray-900 shadow-md'
                  : 'bg-white dark:bg-gray-800 text-gray-600 dark:text-gray-300 hover:bg-gray-100 dark:hover:bg-gray-700 border border-gray-200 dark:border-gray-700'
              }`}
            >
              {cat === 'All' ? '全部风格' : cat}
            </button>
          ))}
        </div>
      </div>

      {/* 风格网格展示区 */}
      <main className="max-w-6xl mx-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        {filteredData.map((data) => (
          <StyleCard key={data.id} data={data} onCopyClick={handleCopy} />
        ))}
      </main>

      {/* 底部 Footer */}
      <footer className="max-w-6xl mx-auto mt-16 py-8 border-t border-gray-200 dark:border-gray-800 text-center text-gray-500 text-sm">
        <p>Tip: 提示词已优化为英文以获得最佳 AI 生成效果。建议替换 Prompt 中的 [presentation slide] 为你需要的具体载体（如 App UI, Web landing page）。</p>
      </footer>

      {/* 全局 Toast 提示 */}
      <Toast message={toastConfig.message} show={toastConfig.show} />
    </div>
  );
}