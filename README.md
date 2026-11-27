# Surat-spesial
Surat spesial untukmu dijah amelia ratri
<!DOCTYPE html>
<html lang="id" class="scroll-smooth"><head><script>(function(){
function slug(s){
  try{return s.trim().toLowerCase().replace(/[^\p{L}\p{N}\s_-]/gu,'').replace(/\s+/g,'-');}
  catch(e){return s.trim().toLowerCase().replace(/[^a-z0-9\s_-]/g,'').replace(/\s+/g,'-');}
}
function findHashTarget(hash){
  if(!hash||hash==='#')return null;
  var raw=hash.charAt(0)==='#'?hash.slice(1):hash;
  var dec=raw;
  try{dec=decodeURIComponent(raw);}catch(e){}
  var el=document.getElementById(raw)||document.getElementById(dec);
  if(el)return el;
  try{
    if(typeof CSS!=='undefined'&&CSS.escape){
      el=document.querySelector('[name="'+CSS.escape(raw)+'"]')||
         document.querySelector('[name="'+CSS.escape(dec)+'"]');
    }else{
      var named=document.getElementsByName(raw);
      if(named&&named.length>0)return named[0];
    }
  }catch(e){}
  if(el)return el;
  var targetSlug=slug(dec);
  if(targetSlug){
    var headings=document.querySelectorAll('h1,h2,h3,h4,h5,h6');
    for(var i=0;i<headings.length;i++){
      if(slug(headings[i].textContent||'')===targetSlug)return headings[i];
    }
  }
  return null;
}
function getInPageHash(a,href){
  if(href.charAt(0)==='#')return href;
  try{
    var u=new URL(href,window.location.href);
    if(u.hash&&u.origin===window.location.origin&&u.pathname===window.location.pathname){
      return u.hash;
    }
  }catch(e){}
  return null;
}
function findAnchor(target){
  var el=target instanceof Element?target:(target&&target.parentElement?target.parentElement:null);
  return el&&typeof el.closest==='function'?el.closest('a'):null;
}
function configureAnchor(a){
  var href=a.getAttribute('href');
  if(!href||href.trim().toLowerCase().indexOf('javascript:')===0||a.hasAttribute('download'))return;
  if(getInPageHash(a,href)!==null)return;
  var t=a.getAttribute('target');
  if(!t||t.toLowerCase()!=='_blank'){a.setAttribute('target','_blank');}
  if(!a.getAttribute('rel')){a.setAttribute('rel','noopener noreferrer');}
}
function configureAllAnchors(){
  var anchors=document.querySelectorAll('a[href]');
  for(var i=0;i<anchors.length;i++){configureAnchor(anchors[i]);}
}
if(document.readyState==='loading'){
  document.addEventListener('DOMContentLoaded',configureAllAnchors,{once:true});
}else{
  configureAllAnchors();
}
document.addEventListener('click',function(event){
  var a=findAnchor(event.target);
  if(a)configureAnchor(a);
},{capture:true});
document.addEventListener('click',function(event){
  if(event.defaultPrevented)return;
  var a=findAnchor(event.target);
  if(!a)return;
  var href=a.getAttribute('href');
  if(!href||href.trim().toLowerCase().indexOf('javascript:')===0||a.hasAttribute('download'))return;
  var hash=getInPageHash(a,href);
  if(hash===null)return;
  event.preventDefault();
  if(hash==='#'){window.scrollTo({top:0,behavior:'smooth'});return;}
  var targetEl=findHashTarget(hash);
  if(targetEl){targetEl.scrollIntoView({behavior:'smooth',block:'start'});}
});
})();</script>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sebuah Pesan Khusus Untuk Dijah Amelia Ratri</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond, Lora & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&amp;family=Lora:ital,wght@0,400;0,500;1,400&amp;family=Plus+Jakarta+Sans:wght@300;400;500;600&amp;display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        letter: ['"Lora"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        cream: {
                            50: '#FDFBF9',
                            100: '#F8F3EE',
                            200: '#EFE5DC',
                        },
                        rose: {
                            dusty: '#B77A74',
                            soft: '#EEDAD7',
                            deep: '#8E534E',
                        },
                        espresso: {
                            900: '#2A211F',
                            700: '#4E3F3C',
                            500: '#7B6965',
                        },
                        gold: {
                            accent: '#C49A6C',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Latar tekstur kertas lembut & animasi */
        body {
            background-color: #FDFBF9;
            color: #2A211F;
            overflow-x: hidden;
        }

        .paper-texture {
            background-image: radial-gradient(rgba(183, 122, 116, 0.08) 1px, transparent 0);
            background-size: 24px 24px;
        }

        /* Transisi layar sampul pembuka */
        #cover-screen {
            transition: transform 1.1s cubic-bezier(0.77, 0, 0.175, 1), opacity 0.9s ease;
        }

        #cover-screen.opened {
            transform: translateY(-100%);
            opacity: 0;
            pointer-events: none;
        }

        /* Animasi denyut lembut pada tombol Buka Surat */
        @keyframes softPulse {
            0%, 100% {
                transform: scale(1);
                box-shadow: 0 10px 25px -5px rgba(183, 122, 116, 0.35);
            }
            50% {
                transform: scale(1.03);
                box-shadow: 0 15px 30px -5px rgba(183, 122, 116, 0.5);
            }
        }

        .btn-pulse {
            animation: softPulse 3s infinite ease-in-out;
        }

        /* Visualizer bar musik */
        @keyframes equalizer {
            0%, 100% { height: 4px; }
            50% { height: 14px; }
        }

        .music-bar {
            width: 2.5px;
            background-color: #8E534E;
            border-radius: 9999px;
            transition: height 0.2s ease;
        }

        .playing .music-bar:nth-child(1) { animation: equalizer 0.9s infinite ease-in-out; }
        .playing .music-bar:nth-child(2) { animation: equalizer 0.6s infinite ease-in-out 0.2s; }
        .playing .music-bar:nth-child(3) { animation: equalizer 1.1s infinite ease-in-out 0.4s; }
        .playing .music-bar:nth-child(4) { animation: equalizer 0.7s infinite ease-in-out 0.1s; }

        /* Animasi muncul perlahan saat digulir */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: opacity 0.9s cubic-bezier(0.22, 1, 0.36, 1), transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Canvas partikel kelopak & perayaan */
        #ambient-canvas, #celebration-canvas {
            position: fixed;
            inset: 0;
            pointer-events: none;
        }
        #ambient-canvas { z-index: 55; }
        #celebration-canvas { z-index: 60; }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:"Plus Jakarta Sans", sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.visible{visibility:visible}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.inset-0{inset:0px}.inset-3{inset:0.75rem}.bottom-3{bottom:0.75rem}.left-3{left:0.75rem}.right-3{right:0.75rem}.right-4{right:1rem}.top-3{top:0.75rem}.top-4{top:1rem}.z-10{z-index:10}.z-40{z-index:40}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.my-5{margin-top:1.25rem;margin-bottom:1.25rem}.my-6{margin-top:1.5rem;margin-bottom:1.5rem}.mb-1\.5{margin-bottom:0.375rem}.mb-10{margin-bottom:2.5rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-5{margin-bottom:1.25rem}.mb-6{margin-bottom:1.5rem}.mb-7{margin-bottom:1.75rem}.mb-8{margin-bottom:2rem}.mt-1{margin-top:0.25rem}.mt-10{margin-top:2.5rem}.mt-12{margin-top:3rem}.mt-2{margin-top:0.5rem}.mt-5{margin-top:1.25rem}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-1\.5{height:0.375rem}.h-10{height:2.5rem}.h-14{height:3.5rem}.h-2\.5{height:0.625rem}.h-3{height:0.75rem}.h-3\.5{height:0.875rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-6{height:1.5rem}.h-8{height:2rem}.h-px{height:1px}.min-h-\[16px\]{min-height:16px}.min-h-screen{min-height:100vh}.w-10{width:2.5rem}.w-14{width:3.5rem}.w-16{width:4rem}.w-4{width:1rem}.w-5{width:1.25rem}.w-6{width:1.5rem}.w-8{width:2rem}.w-full{width:100%}.max-w-2xl{max-width:42rem}.max-w-md{max-width:28rem}.transform{transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3\.5{gap:0.875rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.gap-\[2\.5px\]{gap:2.5px}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.scroll-smooth{scroll-behavior:smooth}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-xl{border-radius:0.75rem}.rounded-bl-xl{border-bottom-left-radius:0.75rem}.rounded-br-xl{border-bottom-right-radius:0.75rem}.rounded-tl-xl{border-top-left-radius:0.75rem}.rounded-tr-xl{border-top-right-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-l{border-left-width:1px}.border-l-4{border-left-width:4px}.border-r{border-right-width:1px}.border-t{border-top-width:1px}.border-cream-200{--tw-border-opacity:1;border-color:rgb(239 229 220 / var(--tw-border-opacity, 1))}.border-espresso-900\/25{border-color:rgb(42 33 31 / 0.25)}.border-gold-accent\/25{border-color:rgb(196 154 108 / 0.25)}.border-gold-accent\/35{border-color:rgb(196 154 108 / 0.35)}.border-gold-accent\/40{border-color:rgb(196 154 108 / 0.4)}.border-gold-accent\/60{border-color:rgb(196 154 108 / 0.6)}.border-rose-dusty{--tw-border-opacity:1;border-color:rgb(183 122 116 / var(--tw-border-opacity, 1))}.border-rose-dusty\/30{border-color:rgb(183 122 116 / 0.3)}.border-rose-dusty\/40{border-color:rgb(183 122 116 / 0.4)}.bg-cream-100\/90{background-color:rgb(248 243 238 / 0.9)}.bg-cream-200\/70{background-color:rgb(239 229 220 / 0.7)}.bg-cream-50{--tw-bg-opacity:1;background-color:rgb(253 251 249 / var(--tw-bg-opacity, 1))}.bg-espresso-900{--tw-bg-opacity:1;background-color:rgb(42 33 31 / var(--tw-bg-opacity, 1))}.bg-espresso-900\/45{background-color:rgb(42 33 31 / 0.45)}.bg-gold-accent\/60{background-color:rgb(196 154 108 / 0.6)}.bg-rose-deep{--tw-bg-opacity:1;background-color:rgb(142 83 78 / var(--tw-bg-opacity, 1))}.bg-rose-soft{--tw-bg-opacity:1;background-color:rgb(238 218 215 / var(--tw-bg-opacity, 1))}.bg-rose-soft\/60{background-color:rgb(238 218 215 / 0.6)}.bg-rose-soft\/70{background-color:rgb(238 218 215 / 0.7)}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/75{background-color:rgb(255 255 255 / 0.75)}.bg-white\/90{background-color:rgb(255 255 255 / 0.9)}.bg-white\/95{background-color:rgb(255 255 255 / 0.95)}.bg-gradient-to-b{background-image:linear-gradient(to bottom, var(--tw-gradient-stops))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-cream-100{--tw-gradient-from:#F8F3EE var(--tw-gradient-from-position);--tw-gradient-to:rgb(248 243 238 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-rose-soft\/50{--tw-gradient-from:rgb(238 218 215 / 0.5) var(--tw-gradient-from-position);--tw-gradient-to:rgb(238 218 215 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-cream-50{--tw-gradient-to:rgb(253 251 249 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #FDFBF9 var(--tw-gradient-via-position), var(--tw-gradient-to)}.via-white{--tw-gradient-to:rgb(255 255 255 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #fff var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-cream-100{--tw-gradient-to:#F8F3EE var(--tw-gradient-to-position)}.to-rose-soft\/40{--tw-gradient-to:rgb(238 218 215 / 0.4) var(--tw-gradient-to-position)}.p-4{padding:1rem}.p-6{padding:1.5rem}.p-7{padding:1.75rem}.p-8{padding:2rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.px-7{padding-left:1.75rem;padding-right:1.75rem}.px-8{padding-left:2rem;padding-right:2rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-12{padding-top:3rem;padding-bottom:3rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.pb-6{padding-bottom:1.5rem}.pt-6{padding-top:1.5rem}.text-left{text-align:left}.text-center{text-align:center}.font-letter{font-family:"Lora", Georgia, serif}.font-sans{font-family:"Plus Jakarta Sans", sans-serif}.font-serif{font-family:"Cormorant Garamond", Georgia, serif}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-\[11px\]{font-size:11px}.text-\[15\.5px\]{font-size:15.5px}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.italic{font-style:italic}.not-italic{font-style:normal}.leading-\[1\.85\]{line-height:1.85}.leading-relaxed{line-height:1.625}.leading-tight{line-height:1.25}.tracking-\[0\.25em\]{letter-spacing:0.25em}.tracking-\[0\.2em\]{letter-spacing:0.2em}.tracking-wide{letter-spacing:0.025em}.tracking-wider{letter-spacing:0.05em}.tracking-widest{letter-spacing:0.1em}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-espresso-500{--tw-text-opacity:1;color:rgb(123 105 101 / var(--tw-text-opacity, 1))}.text-espresso-700{--tw-text-opacity:1;color:rgb(78 63 60 / var(--tw-text-opacity, 1))}.text-espresso-900{--tw-text-opacity:1;color:rgb(42 33 31 / var(--tw-text-opacity, 1))}.text-rose-deep{--tw-text-opacity:1;color:rgb(142 83 78 / var(--tw-text-opacity, 1))}.text-rose-soft{--tw-text-opacity:1;color:rgb(238 218 215 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.opacity-0{opacity:0}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_12px_40px_rgba\(42\2c 33\2c 31\2c 0\.06\)\]{--tw-shadow:0 12px 40px rgba(42,33,31,0.06);--tw-shadow-colored:0 12px 40px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_20px_50px_rgba\(42\2c 33\2c 31\2c 0\.08\)\]{--tw-shadow:0 20px 50px rgba(42,33,31,0.08);--tw-shadow-colored:0 20px 50px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-inner{--tw-shadow:inset 0 2px 4px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:inset 0 2px 4px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-opacity{transition-property:opacity;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-transform{transition-property:transform;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.selection\:bg-rose-soft *::selection{--tw-bg-opacity:1;background-color:rgb(238 218 215 / var(--tw-bg-opacity, 1))}.selection\:text-espresso-900 *::selection{--tw-text-opacity:1;color:rgb(42 33 31 / var(--tw-text-opacity, 1))}.selection\:bg-rose-soft::selection{--tw-bg-opacity:1;background-color:rgb(238 218 215 / var(--tw-bg-opacity, 1))}.selection\:text-espresso-900::selection{--tw-text-opacity:1;color:rgb(42 33 31 / var(--tw-text-opacity, 1))}.hover\:-translate-y-1:hover{--tw-translate-y:-0.25rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.hover\:bg-cream-100:hover{--tw-bg-opacity:1;background-color:rgb(248 243 238 / var(--tw-bg-opacity, 1))}.hover\:bg-cream-200:hover{--tw-bg-opacity:1;background-color:rgb(239 229 220 / var(--tw-bg-opacity, 1))}.hover\:bg-espresso-900:hover{--tw-bg-opacity:1;background-color:rgb(42 33 31 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-deep:hover{--tw-bg-opacity:1;background-color:rgb(142 83 78 / var(--tw-bg-opacity, 1))}.hover\:bg-white:hover{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.hover\:shadow-lg:hover{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.hover\:shadow-md:hover{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.active\:scale-95:active{--tw-scale-x:.95;--tw-scale-y:.95;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.group:hover .group-hover\:translate-x-0\.5{--tw-translate-x:0.125rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@media (min-width: 640px){.sm\:mb-12{margin-bottom:3rem}.sm\:mt-16{margin-top:4rem}.sm\:w-auto{width:auto}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-end{align-items:flex-end}.sm\:p-10{padding:2.5rem}.sm\:p-12{padding:3rem}.sm\:p-8{padding:2rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:py-20{padding-top:5rem;padding-bottom:5rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-4xl{font-size:2.25rem;line-height:2.5rem}.sm\:text-5xl{font-size:3rem;line-height:1}.sm\:text-\[16\.5px\]{font-size:16.5px}.sm\:text-\[26px\]{font-size:26px}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}</style></head>
<body class="font-sans antialiased selection:bg-rose-soft selection:text-espresso-900">

    <!-- Canvas Kelopak Bunga Melayang -->
    <canvas id="ambient-canvas" width="328" height="576"></canvas>
    <!-- Canvas Perayaan Hati -->
    <canvas id="celebration-canvas" width="328" height="576"></canvas>

    <!-- Kontrol Audio Mengambang (Dipatenkan pada Melodi Gitar Akustik & Seruling) -->
    <div id="music-controls" class="fixed top-4 right-4 z-40 flex-col items-end gap-2 hidden">
        <button id="music-toggle" type="button" onclick="toggleAudioPlayback()" aria-label="Putar atau Jeda Lagu" class="flex items-center gap-2.5 rounded-full bg-white/90 backdrop-blur-md border border-rose-dusty/30 px-4 py-2.5 text-xs font-medium text-espresso-900 shadow-sm hover:bg-white transition-all active:scale-95 cursor-pointer">
            <div id="music-bars" class="flex items-end gap-[2.5px] h-3.5 playing">
                <span class="music-bar h-1.5"></span>
                <span class="music-bar h-2.5"></span>
                <span class="music-bar h-1.5"></span>
                <span class="music-bar h-3"></span>
            </div>
            <span id="music-label" class="tracking-wide text-espresso-700">Lagu Diputar</span>
        </button>
    </div>

    <!-- ========================================== -->
    <!-- 1. LAYAR SAMPUL PEMBUKA (COVER ENVELOPE)   -->
    <!-- ========================================== -->
    <section id="cover-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-center bg-gradient-to-b from-cream-100 via-cream-50 to-rose-soft/40 px-6 text-center paper-texture">
        <div class="relative w-full max-w-md rounded-3xl border border-gold-accent/35 bg-white/75 backdrop-blur-sm p-8 sm:p-12 shadow-[0_20px_50px_rgba(42,33,31,0.08)]">
            <!-- Ornamen Sudut -->
            <div class="absolute top-3 left-3 w-6 h-6 border-t border-l border-gold-accent/60 rounded-tl-xl"></div>
            <div class="absolute top-3 right-3 w-6 h-6 border-t border-r border-gold-accent/60 rounded-tr-xl"></div>
            <div class="absolute bottom-3 left-3 w-6 h-6 border-b border-l border-gold-accent/60 rounded-bl-xl"></div>
            <div class="absolute bottom-3 right-3 w-6 h-6 border-b border-r border-gold-accent/60 rounded-br-xl"></div>

            <!-- Ikon Amplop -->
            <div class="mx-auto mb-6 flex h-14 w-14 items-center justify-center rounded-full bg-rose-soft/70 text-rose-deep border border-rose-dusty/30 shadow-inner">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
            </div>

            <p class="text-xs uppercase tracking-[0.25em] text-rose-deep font-medium mb-3">
                Sebuah Pesan Khusus Untukmu
            </p>

            <h1 class="font-serif text-4xl sm:text-5xl font-semibold text-espresso-900 leading-tight mb-4">
                Dijah Amelia Ratri
            </h1>

            <div class="mx-auto my-5 h-px w-16 bg-gold-accent/60"></div>

            <p class="font-letter italic text-sm sm:text-base text-espresso-700 mb-8 leading-relaxed">
                Dari seseorang yang selalu menyayangimu,<br>
                <span class="not-italic font-medium text-espresso-900">Nafis Omar Rifqi</span>
            </p>

            <button id="open-letter-btn" type="button" onclick="openLetterEnvelope()" class="btn-pulse group inline-flex items-center justify-center gap-2.5 rounded-full bg-rose-deep hover:bg-espresso-900 text-white px-8 py-3.5 text-sm font-medium tracking-wide transition-all duration-300 cursor-pointer">
                <span>Buka Surat</span>
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-rose-soft group-hover:translate-x-0.5 transition-transform" viewBox="0 0 20 20" fill="currentColor">
                    <path fill-rule="evenodd" d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z" clip-rule="evenodd"></path>
                </svg>
            </button>

            <p class="mt-5 text-[11px] text-espresso-500">
                Ketuk tombol di atas untuk membuka &amp; memutar melodi lembut
            </p>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- 2. ISI UTAMA SURAT                          -->
    <!-- ========================================== -->
    <main id="main-content" class="relative z-10 min-h-screen py-12 sm:py-20 px-4 sm:px-6 paper-texture">
        <div class="mx-auto max-w-2xl">

            <!-- Header Atas -->
            <header class="text-center mb-10 sm:mb-12 reveal visible">
                <span class="inline-block rounded-full bg-rose-soft/60 px-4 py-1 text-xs font-medium tracking-widest uppercase text-rose-deep mb-4">
                    Jumat, 27 November 2026
                </span>
                <h2 class="font-serif text-3xl sm:text-4xl font-semibold text-espresso-900">
                    Kejujuran dari Hati
                </h2>
                <p class="mt-2 text-sm text-espresso-500">
                    Ditulis dengan penuh penyesalan dan ketulusan
                </p>
            </header>

            <!-- Kartu Surat Elegan -->
            <article class="relative rounded-3xl bg-white/95 border border-cream-200 p-7 sm:p-12 shadow-[0_12px_40px_rgba(42,33,31,0.06)] reveal visible">
                <div class="pointer-events-none absolute inset-3 rounded-2xl border border-gold-accent/25"></div>

                <!-- Salam Pembuka -->
                <p class="font-serif text-2xl sm:text-[26px] font-semibold text-espresso-900 mb-6">
                    Untuk Dijah Amelia Ratri,
                </p>

                <!-- Paragraf Surat -->
                <div class="space-y-5 font-letter text-[15.5px] sm:text-[16.5px] leading-[1.85] text-espresso-700">
                    <p class="reveal visible">
                        Melalui ruang kecil yang aku buat khusus untukmu ini, aku ingin menyampaikan permintaan maaf yang paling tulus dari lubuk hatiku. Aku sadar bahwa sikap, ucapan, atau emosiku belakangan ini telah membuat hatimu terluka, terasa berat, dan kecewa.
                    </p>

                    <p class="reveal visible">
                        Tidak ada pembenaran apa pun atas hal yang membuatmu bersedih. Ketika emosi mengambil alih, aku sering kali lupa bahwa hal terpenting bukanlah siapa yang merasa paling benar, melainkan menjaga perasaan orang yang paling aku sayangi. Kamu berhak mendapatkan kesabaran, kelembutan, dan ruang yang aman saat bersamaku—bukan justru tekanan atau jarak.
                    </p>

                    <!-- Kotak Pengakuan Tulus -->
                    <blockquote class="my-6 rounded-2xl bg-cream-100/90 border-l-4 border-rose-dusty px-5 py-4 italic text-espresso-900 reveal visible">
                        “Aku minta maaf karena tadi terbawa emosi dan tidak langsung membujuk serta menanyai kamu kenapa bisa marah kepadaku. Aku juga minta maaf jika akhir-akhir ini aku kurang peka atau membuat harimu terasa jenuh.”
                    </blockquote>

                    <p class="reveal visible">
                        Aku mengerti jika kamu butuh waktu untuk menenangkan pikiran atau meredakan rasa kecewamu. Terima kasih karena selama ini kamu sudah menjadi sosok yang begitu sabar, peduli, dan tulus hadir di sisiku. Kehadiranmu sangat berarti bagiku, dan aku tidak ingin ego sesaat merusak apa yang sudah kita bangun bersama.
                    </p>

                    <p class="reveal visible">
                        Aku berjanji akan terus belajar mengendalikan diriku dengan lebih dewasa, lebih banyak mendengar sebelum bereaksi, dan memastikan kamu selalu merasa dihargai serta disayangi. Aku tidak memaksamu untuk langsung melupakan semuanya hari ini—ambillah waktu yang kamu butuhkan. Aku ada di sini, siap mendengar ceritamu kapan pun kamu siap.
                    </p>
                </div>

                <!-- Tanda Tangan -->
                <div class="mt-10 pt-6 border-t border-cream-200 flex flex-col sm:flex-row sm:items-end justify-between gap-6 reveal visible">
                    <div>
                        <p class="font-letter italic text-sm text-espresso-500 mb-3">
                            Dengan penuh penyesalan dan kasih sayang,
                        </p>
                        <p class="font-serif text-2xl sm:text-3xl font-semibold text-espresso-900">
                            Nafis Omar Rifqi
                        </p>
                    </div>
                    <div class="text-xs text-rose-deep font-medium tracking-wider uppercase">
                        Selalu Menyayangimu ♥
                    </div>
                </div>
            </article>

            <!-- ========================================== -->
            <!-- 3. TIGA KARTU REFLEKSI & JANJI             -->
            <!-- ========================================== -->
            <section class="mt-12 sm:mt-16 reveal visible">
                <div class="text-center mb-7">
                    <p class="text-xs uppercase tracking-[0.2em] text-rose-deep font-medium">Refleksi Kecil</p>
                    <h3 class="font-serif text-2xl sm:text-3xl font-semibold text-espresso-900 mt-1">
                        Catatan dari Hatiku Untukmu
                    </h3>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <!-- Kartu 1 -->
                    <div class="rounded-2xl bg-white/90 border border-cream-200 p-6 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all duration-300">
                        <div class="mb-3 inline-flex h-10 w-10 items-center justify-center rounded-xl bg-rose-soft/60 text-rose-deep">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <h4 class="font-serif text-xl font-semibold text-espresso-900 mb-2">Hal yang Aku Sadari</h4>
                        <p class="text-xs sm:text-sm leading-relaxed text-espresso-700">
                            Emosi tidak pernah menyelesaikan masalah. Saat kamu diam atau marah, seharusnya aku merangkul dan mendengarkanmu, bukan ikut terpancing.
                        </p>
                    </div>

                    <!-- Kartu 2 -->
                    <div class="rounded-2xl bg-white/90 border border-cream-200 p-6 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all duration-300">
                        <div class="mb-3 inline-flex h-10 w-10 items-center justify-center rounded-xl bg-rose-soft/60 text-rose-deep">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                            </svg>
                        </div>
                        <h4 class="font-serif text-xl font-semibold text-espresso-900 mb-2">Terima Kasihku</h4>
                        <p class="text-xs sm:text-sm leading-relaxed text-espresso-700">
                            Terima kasih sudah bertahan, memahamiku di banyak keadaan, dan tetap menjadi rumah terhangat yang selalu aku rindukan setiap hari.
                        </p>
                    </div>

                    <!-- Kartu 3 -->
                    <div class="rounded-2xl bg-white/90 border border-cream-200 p-6 shadow-sm hover:shadow-md hover:-translate-y-1 transition-all duration-300">
                        <div class="mb-3 inline-flex h-10 w-10 items-center justify-center rounded-xl bg-rose-soft/60 text-rose-deep">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"></path>
                            </svg>
                        </div>
                        <h4 class="font-serif text-xl font-semibold text-espresso-900 mb-2">Janjiku Untukmu</h4>
                        <p class="text-xs sm:text-sm leading-relaxed text-espresso-700">
                            Aku akan lebih sabar, lebih hadir secara utuh, dan selalu berusaha membuat hubungan kita kembali ringan, hangat, dan penuh tawa.
                        </p>
                    </div>
                </div>
            </section>

            <!-- ========================================== -->
            <!-- 4. BAGIAN RESPONS INTERAKTIF               -->
            <!-- ========================================== -->
            <section class="mt-12 sm:mt-16 rounded-3xl bg-gradient-to-br from-rose-soft/50 via-white to-cream-100 border border-rose-dusty/30 p-7 sm:p-10 text-center shadow-sm reveal visible">
                <p class="text-xs uppercase tracking-[0.2em] text-rose-deep font-medium mb-2">
                    Setelah Kamu Membaca Ini
                </p>
                <h3 class="font-serif text-2xl sm:text-3xl font-semibold text-espresso-900 mb-3">
                    Bagaimana Perasaanmu Sekarang, Dijah?
                </h3>
                <p class="text-sm text-espresso-700 max-w-md mx-auto mb-7 leading-relaxed">
                    Pilih salah satu respons di bawah ini agar aku tahu apa yang sedang kamu rasakan. Tidak perlu terburu-buru.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-3.5">
                    <button type="button" onclick="handleResponse('forgive')" class="w-full sm:w-auto rounded-full bg-rose-deep hover:bg-espresso-900 text-white px-7 py-3.5 text-sm font-medium shadow-md hover:shadow-lg transition-all active:scale-95 cursor-pointer">
                        Aku Maafin ❤️
                    </button>

                    <button type="button" onclick="handleResponse('talk')" class="w-full sm:w-auto rounded-full bg-white hover:bg-cream-100 text-espresso-900 border border-rose-dusty/40 px-7 py-3.5 text-sm font-medium shadow-sm transition-all active:scale-95 cursor-pointer">
                        Kita Ngobrol Pelan-pelan Ya ☕
                    </button>
                </div>
            </section>

            <!-- Footer -->
            <footer class="mt-12 text-center text-xs text-espresso-500 pb-6">
                Dibuat khusus untuk <span class="font-medium text-espresso-700">Dijah Amelia Ratri</span> • 27 November 2026
                
            </footer>
        </div>
    </main>

    <!-- ========================================== -->
    <!-- MODAL BALASAN PESAN                        -->
    <!-- ========================================== -->
    <div id="response-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-espresso-900/45 backdrop-blur-sm px-4">
        <div class="relative w-full max-w-md rounded-3xl bg-cream-50 border border-gold-accent/40 p-7 sm:p-8 text-center shadow-2xl transform transition-all">
            <button type="button" onclick="closeModal()" aria-label="Tutup" class="absolute top-4 right-4 flex h-8 w-8 items-center justify-center rounded-full bg-cream-200/70 text-espresso-700 hover:bg-cream-200 transition-colors cursor-pointer">
                ✕
            </button>

            <div id="modal-icon" class="mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-full bg-rose-soft text-2xl">
                ❤️
            </div>

            <h4 id="modal-title" class="font-serif text-2xl sm:text-3xl font-semibold text-espresso-900 mb-2">
                Terima Kasih Banyak, Sayang
            </h4>

            <p id="modal-desc" class="text-sm text-espresso-700 leading-relaxed mb-5">
                Terima kasih sudah membuka hatimu lagi. Aku janji akan menjagamu dengan jauh lebih baik mulai hari ini.
            </p>

            <!-- Kotak Pesan Siap Salin untuk WhatsApp -->
            <div class="rounded-2xl bg-white border border-cream-200 p-4 text-left mb-5">
                <p class="text-[11px] uppercase tracking-wider text-espresso-500 font-medium mb-1.5">
                    Pesan balasan untuk dikirim ke Nafis:
                </p>
                <p id="reply-message-text" class="font-letter italic text-sm text-espresso-900 leading-relaxed">
                    "Aku sudah baca suratnya, Fis. Aku maafin kamu. Lain kali jangan kebawa emosi lagi ya, kita obrolin baik-baik ❤️"
                </p>
            </div>

            <div class="flex flex-col gap-2.5">
                <button type="button" onclick="copyReplyMessage()" class="w-full rounded-full bg-rose-deep hover:bg-espresso-900 text-white py-3 px-6 text-sm font-medium transition-all active:scale-95 cursor-pointer">
                    Salin Pesan Balasan
                </button>
                <p id="copy-feedback" class="text-xs font-medium text-emerald-700 h-4 opacity-0 transition-opacity">
                    Pesan berhasil disalin! Silakan tempel di WhatsApp Nafis ✨
                </p>
            </div>
        </div>
    </div>

    <script>
        /* ========================================================
           1. AUDIO ENGINE PATEN (AKUSTIK GITAR & SERULING LEMBUT)
           ======================================================== */
        let audioCtx = null;
        let isPlaying = false;
        let musicInterval = null;
        let stepIndex = 0;

        // Progresi lembut terinspirasi petikan gitar akustik & seruling hangat
        const melodySequence = [
            { bass: 146.83, chord: [220.00, 293.66, 369.99], flute: 587.33 }, // Dmaj
            { bass: 146.83, chord: [220.00, 329.63, 369.99], flute: 659.25 },
            { bass: 110.00, chord: [220.00, 277.18, 329.63], flute: 739.99 }, // A
            { bass: 110.00, chord: [220.00, 277.18, 329.63], flute: 659.25 },
            { bass: 123.47, chord: [246.94, 293.66, 369.99], flute: 587.33 }, // Bm
            { bass: 123.47, chord: [246.94, 293.66, 369.99], flute: 493.88 },
            { bass: 98.00,  chord: [196.00, 246.94, 293.66], flute: 587.33 }, // G
            { bass: 110.00, chord: [220.00, 277.18, 329.63], flute: 659.25 }  // A
        ];

        function playAcousticStep() {
            if (!audioCtx || !isPlaying) return;
            const now = audioCtx.currentTime;
            const step = melodySequence[stepIndex % melodySequence.length];

            // Petikan bass gitar lembut
            const bassOsc = audioCtx.createOscillator();
            const bassGain = audioCtx.createGain();
            bassOsc.type = 'triangle';
            bassOsc.frequency.setValueAtTime(step.bass, now);
            bassGain.gain.setValueAtTime(0.001, now);
            bassGain.gain.linearRampToValueAtTime(0.06, now + 0.04);
            bassGain.gain.exponentialRampToValueAtTime(0.0008, now + 1.5);
            bassOsc.connect(bassGain);
            bassGain.connect(audioCtx.destination);
            bassOsc.start(now);
            bassOsc.stop(now + 1.55);

            // Arpeggio petikan gitar akustik
            step.chord.forEach((freq, idx) => {
                const startTime = now + idx * 0.22;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, startTime);
                gain.gain.setValueAtTime(0.001, startTime);
                gain.gain.linearRampToValueAtTime(0.032, startTime + 0.03);
                gain.gain.exponentialRampToValueAtTime(0.0008, startTime + 1.1);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(startTime);
                osc.stop(startTime + 1.15);
            });

            // Alunan seruling lembut di atas petikan gitar
            const fluteOsc = audioCtx.createOscillator();
            const fluteGain = audioCtx.createGain();
            fluteOsc.type = 'sine';
            fluteOsc.frequency.setValueAtTime(step.flute, now + 0.1);
            fluteGain.gain.setValueAtTime(0.0005, now + 0.1);
            fluteGain.gain.linearRampToValueAtTime(0.024, now + 0.45);
            fluteGain.gain.exponentialRampToValueAtTime(0.0005, now + 1.55);
            fluteOsc.connect(fluteGain);
            fluteGain.connect(audioCtx.destination);
            fluteOsc.start(now + 0.1);
            fluteOsc.stop(now + 1.6);

            stepIndex++;
        }

        function startAmbientMusic() {
            try {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (!audioCtx && AudioContextClass) {
                    audioCtx = new AudioContextClass();
                }
                if (audioCtx && audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
                if (!isPlaying) {
                    isPlaying = true;
                    playAcousticStep();
                    musicInterval = setInterval(playAcousticStep, 1600);
                }
                updateMusicUI(true);
            } catch (e) {
                console.warn('Audio tidak tersedia:', e);
            }
        }

        function stopAmbientMusic() {
            isPlaying = false;
            if (musicInterval) {
                clearInterval(musicInterval);
                musicInterval = null;
            }
            updateMusicUI(false);
        }

        function toggleAudioPlayback() {
            if (isPlaying) {
                stopAmbientMusic();
            } else {
                startAmbientMusic();
            }
        }

        function updateMusicUI(active) {
            const bars = document.getElementById('music-bars');
            const label = document.getElementById('music-label');
            if (!bars || !label) return;
            if (active) {
                bars.classList.add('playing');
                label.textContent = 'Lagu Diputar';
            } else {
                bars.classList.remove('playing');
                label.textContent = 'Lagu Dijeda';
            }
        }

        /* ========================================================
           2. BUKA AMPLOP SURAT & ANIMASI REVEAL
           ======================================================== */
        function openLetterEnvelope() {
            const cover = document.getElementById('cover-screen');
            const controls = document.getElementById('music-controls');
            if (cover) {
                cover.classList.add('opened');
            }
            if (controls) {
                controls.classList.remove('hidden');
                controls.classList.add('flex');
            }
            startAmbientMusic();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            triggerRevealCheck();
        }

        function triggerRevealCheck() {
            const elements = document.querySelectorAll('.reveal');
            elements.forEach((el, index) => {
                setTimeout(() => {
                    el.classList.add('visible');
                }, index * 90);
            });
        }

        /* ========================================================
           3. MODAL BALASAN INTERAKTIF
           ======================================================== */
        function handleResponse(type) {
            const modal = document.getElementById('response-modal');
            const icon = document.getElementById('modal-icon');
            const title = document.getElementById('modal-title');
            const desc = document.getElementById('modal-desc');
            const replyText = document.getElementById('reply-message-text');
            const feedback = document.getElementById('copy-feedback');

            if (feedback) feedback.classList.add('opacity-0');

            if (type === 'forgive') {
                icon.textContent = '❤️';
                title.textContent = 'Terima Kasih Banyak, Sayang';
                desc.textContent = 'Terima kasih sudah membuka hatimu lagi. Aku janji akan menjagamu dengan jauh lebih baik mulai hari ini.';
                replyText.textContent = '"Aku sudah baca suratnya, Fis. Aku maafin kamu. Lain kali jangan kebawa emosi lagi ya, kita obrolin baik-baik ❤️"';
                launchCelebrationHearts();
            } else {
                icon.textContent = '☕';
                title.textContent = 'Aku Siap Mendengarkanmu';
                desc.textContent = 'Ambil waktumu pelan-pelan ya. Kapan pun kamu siap cerita, aku ada di sini buat dengerin semuanya.';
                replyText.textContent = '"Aku sudah baca suratnya, Fis. Nanti kita ketemu atau ngobrol pelan-pelan ya, ada hal yang mau aku ceritain juga ☕"';
            }

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeModal() {
            const modal = document.getElementById('response-modal');
            if (modal) {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        function copyReplyMessage() {
            const replyText = document.getElementById('reply-message-text');
            const feedback = document.getElementById('copy-feedback');
            if (!replyText) return;

            const tempInput = document.createElement('textarea');
            tempInput.value = replyText.textContent.trim();
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            if (feedback) {
                feedback.classList.remove('opacity-0');
            }
        }

        /* ========================================================
           4. UNDUH / SALIN FILE HTML BERSIH UNTUK DIKIRIM KE DIJAH
           ======================================================== */
        function buildCleanHtmlString() {
            const cloneDoc = document.documentElement.cloneNode(true);
            const downloadBar = cloneDoc.querySelector('#owner-download-bar');
            if (downloadBar) {
                downloadBar.remove();
            }
            const cleanCover = cloneDoc.querySelector('#cover-screen');
            if (cleanCover) {
                cleanCover.classList.remove('opened');
            }
            const cleanControls = cloneDoc.querySelector('#music-controls');
            if (cleanControls) {
                cleanControls.classList.add('hidden');
                cleanControls.classList.remove('flex');
            }
            return '<!DOCTYPE html>\n' + cloneDoc.outerHTML;
        }

        function downloadCleanHtmlFile() {
            const statusMsg = document.getElementById('download-status-msg');
            try {
                const fullHtml = buildCleanHtmlString();
                const dataUri = 'data:text/html;charset=utf-8,' + encodeURIComponent(fullHtml);

                const link = document.createElement('a');
                link.setAttribute('href', dataUri);
                link.setAttribute('download', 'Untuk_Dijah_Amelia_Ratri.html');
                link.style.display = 'none';
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);

                if (statusMsg) {
                    statusMsg.textContent = 'File mulai diunduh! Jika browser memblokir unduhan, gunakan tombol "Salin Kode HTML" di sebelahnya.';
                }
            } catch (err) {
                if (statusMsg) {
                    statusMsg.textContent = 'Browser membatasi unduhan langsung. Silakan tekan tombol "Salin Kode HTML" di sebelahnya.';
                }
            }
        }

        function copyCleanHtmlCode() {
            const statusMsg = document.getElementById('download-status-msg');
            const fullHtml = buildCleanHtmlString();
            const tempInput = document.createElement('textarea');
            tempInput.value = fullHtml;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            if (statusMsg) {
                statusMsg.textContent = 'Kode HTML bersih berhasil disalin! Tinggal tempel (Paste) di tiiny.host atau simpan sebagai .html ✨';
            }
        }

        /* ========================================================
           5. ANIMASI KELOPAK BUNGA & PERAYAAN HATI
           ======================================================== */
        const ambientCanvas = document.getElementById('ambient-canvas');
        const ambientCtx = ambientCanvas.getContext('2d');
        let petals = [];

        function resizeCanvases() {
            if (!ambientCanvas) return;
            ambientCanvas.width = window.innerWidth;
            ambientCanvas.height = window.innerHeight;
            const celebCanvas = document.getElementById('celebration-canvas');
            if (celebCanvas) {
                celebCanvas.width = window.innerWidth;
                celebCanvas.height = window.innerHeight;
            }
        }

        function initPetals() {
            petals = [];
            const count = Math.min(32, Math.max(16, Math.floor(window.innerWidth / 30)));
            for (let i = 0; i < count; i++) {
                petals.push({
                    x: Math.random() * (ambientCanvas.width || window.innerWidth),
                    y: Math.random() * (ambientCanvas.height || window.innerHeight),
                    size: 5 + Math.random() * 5,
                    speedY: 0.45 + Math.random() * 0.65,
                    speedX: -0.35 + Math.random() * 0.7,
                    angle: Math.random() * Math.PI * 2,
                    spin: (Math.random() - 0.5) * 0.025,
                    alpha: 0.35 + Math.random() * 0.35
                });
            }
        }

        function animatePetals() {
            if (!ambientCtx || !ambientCanvas) return;
            ambientCtx.clearRect(0, 0, ambientCanvas.width, ambientCanvas.height);
            petals.forEach(p => {
                p.y += p.speedY;
                p.x += p.speedX + Math.sin(p.angle) * 0.3;
                p.angle += p.spin;

                if (p.y > ambientCanvas.height + 15) {
                    p.y = -15;
                    p.x = Math.random() * ambientCanvas.width;
                }

                ambientCtx.save();
                ambientCtx.translate(p.x, p.y);
                ambientCtx.rotate(p.angle);
                ambientCtx.fillStyle = `rgba(183, 122, 116, ${p.alpha})`;
                ambientCtx.beginPath();
                ambientCtx.ellipse(0, 0, p.size, p.size * 0.58, 0, 0, Math.PI * 2);
                ambientCtx.fill();
                ambientCtx.restore();
            });
            requestAnimationFrame(animatePetals);
        }

        function launchCelebrationHearts() {
            const canvas = document.getElementById('celebration-canvas');
            const ctx = canvas.getContext('2d');
            const hearts = [];
            const colors = ['#B77A74', '#8E534E', '#C49A6C', '#E5989B'];

            for (let i = 0; i < 45; i++) {
                hearts.push({
                    x: canvas.width / 2 + (Math.random() - 0.5) * 140,
                    y: canvas.height * 0.6,
                    vx: (Math.random() - 0.5) * 7,
                    vy: -4 - Math.random() * 6,
                    size: 10 + Math.random() * 8,
                    color: colors[Math.floor(Math.random() * colors.length)],
                    alpha: 1
                });
            }

            function renderHearts() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                let active = false;
                hearts.forEach(h => {
                    h.x += h.vx;
                    h.y += h.vy;
                    h.vy += 0.14;
                    h.alpha -= 0.014;
                    if (h.alpha > 0) {
                        active = true;
                        ctx.save();
                        ctx.globalAlpha = h.alpha;
                        ctx.fillStyle = h.color;
                        ctx.font = `${h.size}px serif`;
                        ctx.fillText('♥', h.x, h.y);
                        ctx.restore();
                    }
                });
                if (active) {
                    requestAnimationFrame(renderHearts);
                } else {
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                }
            }
            renderHearts();
        }

        function initAllAnimations() {
            resizeCanvases();
            initPetals();
            animatePetals();

            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            }, { threshold: 0.08 });

            document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
        }

        window.addEventListener('resize', resizeCanvases);
        if (document.readyState === 'loading') {
            document.addEventListener('DOMContentLoaded', initAllAnimations);
        } else {
            initAllAnimations();
        }
    </script>

</body></html>
