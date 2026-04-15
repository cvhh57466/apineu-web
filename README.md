"use client";
import React from 'react';

// 1. 全局動態漸變背景 (Google 靈動風)
const FluidBackground = () => (
  <div className="fixed inset-0 z-0 overflow-hidden bg-slate-950">
    <div 
      className="absolute top-[-10%] left-[-10%] w-[50vw] h-[50vw] rounded-full bg-blue-600/20 blur-[100px] mix-blend-screen animate-pulse" 
      style={{ animationDuration: '8s' }} 
    />
    <div 
      className="absolute top-[20%] right-[-10%] w-[60vw] h-[60vw] rounded-full bg-purple-600/20 blur-[120px] mix-blend-screen animate-pulse" 
      style={{ animationDuration: '12s' }} 
    />
    <div 
      className="absolute bottom-[-20%] left-[20%] w-[70vw] h-[70vw] rounded-full bg-pink-600/10 blur-[100px] mix-blend-screen animate-pulse" 
      style={{ animationDuration: '10s' }} 
    />
  </div>
);

// 2. 商業化歡迎頁面
const WelcomeHero = () => (
  <div className="flex flex-col items-center justify-center text-center space-y-6 p-6">
    <h1 className="text-6xl md:text-8xl font-extrabold tracking-tighter text-transparent bg-clip-text bg-gradient-to-r from-blue-400 via-purple-400 to-pink-400 drop-shadow-2xl">
      apineu.live
    </h1>
    <p className="text-xl md:text-2xl text-slate-300 font-light tracking-wide">
      Your Ultimate AI Conduit.
    </p>
    <button className="mt-8 px-8 py-4 rounded-full bg-white/5 backdrop-blur-md border border-white/10 text-white font-medium hover:bg-white/10 transition-all duration-300 shadow-[0_0_20px_rgba(255,255,255,0.05)] hover:shadow-[0_0_30px_rgba(255,255,255,0.15)] hover:-translate-y-1">
      Get Started
    </button>
  </div>
);

// 3. 毛玻璃對話輸入框
const ChatInputBar = () => (
  <div className="w-full max-w-3xl mx-auto rounded-3xl bg-white/5 backdrop-blur-xl border border-white/10 p-2 shadow-2xl flex items-center transition-all duration-300 focus-within:bg-white/10 focus-within:border-white/20">
    <input
      type="text"
      placeholder="Message apineu.live..."
      className="flex-1 bg-transparent border-none outline-none text-white px-4 py-3 placeholder-slate-400 font-light"
    />
    <button className="p-3 rounded-2xl bg-gradient-to-r from-blue-500 to-purple-600 text-white hover:opacity-90 transition-opacity shadow-lg">
      <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M14 5l7 7m0 0l-7 7m7-7H3" />
      </svg>
    </button>
  </div>
);

// 主要頁面輸出
export default function Page() {
  return (
    <main className="relative min-h-screen overflow-hidden bg-slate-950 font-sans selection:bg-purple-500/30">
      <FluidBackground />
      <div className="relative z-10 flex flex-col h-screen">
        <div className="flex-1 flex items-center justify-center">
          <WelcomeHero />
        </div>
        <div className="pb-8 pt-4 px-4 w-full max-w-4xl mx-auto">
          <ChatInputBar />
        </div>
      </div>
    </main>
  );
}
