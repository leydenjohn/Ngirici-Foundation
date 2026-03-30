<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wangui Ngirici Foundation</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --forest:#1a3a2a;--forest-mid:#2d5c43;--sage:#5a8a6e;
  --gold:#c8902a;--gold-light:#e8b84b;--gold-pale:#f5e5c0;
  --cream:#f8f4ec;--warm-white:#fdfaf5;--charcoal:#2a2520;
  --muted:#7a7268;--border:rgba(26,58,42,0.12);
  --red:#a83030;--blue:#1e3a5f;--teal:#1a4a45;
}
html{scroll-behavior:smooth}
body{font-family:'DM Sans',sans-serif;background:var(--warm-white);color:var(--charcoal);overflow-x:hidden}

/* ══ NAV ══ */
nav{
  position:fixed;top:0;left:0;right:0;z-index:200;
  display:flex;align-items:center;justify-content:space-between;
  padding:1rem 5%;
  background:rgba(253,250,245,0.96);backdrop-filter:blur(14px);
  border-bottom:1px solid var(--border);
  transition:all .3s;
}
.nav-logo{
  font-family:'Cormorant Garamond',serif;font-size:1.1rem;font-weight:600;
  color:var(--forest);letter-spacing:.01em;line-height:1.2;cursor:pointer;text-decoration:none;
}
.nav-logo span{display:block;font-size:.62rem;font-weight:300;color:var(--gold);letter-spacing:.12em;text-transform:uppercase}
.nav-links{display:flex;gap:0;list-style:none}
.nav-links li a{
  display:block;padding:.5rem 1rem;
  text-decoration:none;font-size:.78rem;font-weight:400;
  color:var(--muted);letter-spacing:.04em;text-transform:uppercase;
  transition:color .2s;cursor:pointer;border-bottom:2px solid transparent;
}
.nav-links li a:hover{color:var(--forest)}
.nav-links li a.active{color:var(--forest);border-bottom-color:var(--gold)}
.nav-cta{
  padding:.5rem 1.5rem;background:var(--forest);
  color:var(--cream);font-size:.75rem;font-weight:500;
  text-decoration:none;letter-spacing:.06em;text-transform:uppercase;
  transition:background .2s,transform .15s;cursor:pointer;border:none;
}
.nav-cta:hover{background:var(--gold);transform:translateY(-1px)}

/* ══ PAGE SYSTEM ══ */
.page{display:none;animation:fadeIn .45s ease}
.page.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}

/* ══ SHARED ══ */
.section-tag{font-size:.7rem;font-weight:500;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:.8rem;display:block}
.section-title{font-family:'Cormorant Garamond',serif;font-size:clamp(1.8rem,3.2vw,2.8rem);font-weight:400;line-height:1.15;color:var(--forest);margin-bottom:1rem}
.section-body{font-size:.95rem;line-height:1.82;color:var(--muted);max-width:540px}
.btn-primary{padding:.85rem 2rem;background:var(--gold);color:var(--forest);font-size:.8rem;font-weight:500;text-decoration:none;letter-spacing:.06em;text-transform:uppercase;transition:background .2s,transform .15s;display:inline-block;cursor:pointer;border:none}
.btn-primary:hover{background:var(--gold-light);transform:translateY(-2px)}
.btn-outline{padding:.85rem 2rem;border:1.5px solid var(--forest);color:var(--forest);font-size:.8rem;font-weight:400;text-decoration:none;letter-spacing:.06em;text-transform:uppercase;display:inline-block;transition:all .2s;cursor:pointer;background:transparent}
.btn-outline:hover{background:var(--forest);color:var(--cream)}
.btn-dark{padding:.85rem 2rem;background:var(--forest);color:var(--cream);font-size:.8rem;font-weight:500;text-decoration:none;letter-spacing:.06em;text-transform:uppercase;display:inline-block;transition:background .2s;cursor:pointer;border:none}
.btn-dark:hover{background:var(--gold)}

/* ════════════════════════════
   PAGE 1 — HOME
════════════════════════════ */
.home-hero{
  min-height:100vh;background:var(--forest);
  display:grid;grid-template-columns:1fr 1fr;align-items:center;
  padding:7rem 5% 4rem;position:relative;overflow:hidden;
}
.home-hero::before{
  content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse at 70% 50%, rgba(200,144,42,.08) 0%, transparent 65%),
             url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23ffffff' fill-opacity='0.02'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/svg%3E");
}
.home-hero-left{position:relative;z-index:2}
.hero-eyebrow{display:inline-flex;align-items:center;gap:.6rem;font-size:.68rem;font-weight:500;letter-spacing:.18em;text-transform:uppercase;color:var(--gold-light);margin-bottom:1.5rem}
.hero-eyebrow::before{content:'';width:28px;height:1px;background:var(--gold)}
.home-hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(3rem,5.5vw,5.5rem);font-weight:300;color:var(--cream);line-height:1.06;letter-spacing:-.01em;margin-bottom:1.6rem}
.home-hero h1 em{font-style:italic;color:var(--gold-light)}
.home-hero .hero-sub{font-size:1rem;font-weight:300;line-height:1.78;color:rgba(248,244,236,.68);max-width:460px;margin-bottom:2.5rem}
.hero-actions{display:flex;gap:1rem;flex-wrap:wrap}
.home-hero-right{position:relative;z-index:2;display:flex;justify-content:center}
.hero-stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:2px;background:rgba(200,144,42,.2)}
.hero-stat{background:rgba(26,58,42,.8);padding:2rem 1.8rem;backdrop-filter:blur(6px)}
.hero-stat-num{font-family:'Cormorant Garamond',serif;font-size:2.8rem;font-weight:300;color:var(--gold-light);display:block;line-height:1;margin-bottom:.35rem}
.hero-stat-label{font-size:.72rem;color:rgba(248,244,236,.55);letter-spacing:.06em;text-transform:uppercase;line-height:1.45}

/* pillars preview */
.home-pillars{display:grid;grid-template-columns:repeat(4,1fr);gap:0;border-top:3px solid var(--gold)}
.hp-card{padding:2.5rem 2rem;border-right:1px solid var(--border);position:relative;overflow:hidden;transition:background .3s,transform .2s;cursor:pointer}
.hp-card:last-child{border-right:none}
.hp-card:hover{background:var(--cream);transform:translateY(-3px)}
.hp-card::after{content:'→';position:absolute;bottom:1.5rem;right:1.5rem;font-size:1.2rem;color:var(--gold);opacity:0;transition:opacity .2s,transform .2s;transform:translateX(-6px)}
.hp-card:hover::after{opacity:1;transform:translateX(0)}
.hp-icon{font-size:1.8rem;margin-bottom:1rem;display:block}
.hp-name{font-family:'Cormorant Garamond',serif;font-size:1.35rem;font-weight:600;color:var(--forest);margin-bottom:.6rem}
.hp-desc{font-size:.83rem;line-height:1.7;color:var(--muted)}

/* impact numbers */
.home-impact{background:var(--cream);padding:5rem 5%}
.hi-grid{display:grid;grid-template-columns:1fr 2fr;gap:5rem;align-items:center}
.hi-nums{display:grid;grid-template-columns:1fr 1fr;gap:2px;background:var(--border)}
.hi-num{background:var(--warm-white);padding:2rem;text-align:center}
.hi-big{font-family:'Cormorant Garamond',serif;font-size:3rem;font-weight:300;color:var(--forest);display:block;line-height:1}
.hi-small{font-size:.72rem;color:var(--muted);letter-spacing:.05em;text-transform:uppercase;margin-top:.4rem;line-height:1.5}

/* home CTA band */
.home-cta-band{background:var(--gold);padding:4rem 5%;display:flex;justify-content:space-between;align-items:center;gap:2rem;flex-wrap:wrap}
.home-cta-band h2{font-family:'Cormorant Garamond',serif;font-size:2.2rem;font-weight:400;color:var(--forest);max-width:520px;line-height:1.2}
.btn-forest{padding:.9rem 2.2rem;background:var(--forest);color:var(--cream);font-size:.82rem;font-weight:500;text-decoration:none;letter-spacing:.06em;text-transform:uppercase;cursor:pointer;border:none;transition:background .2s,transform .15s;white-space:nowrap}
.btn-forest:hover{background:var(--charcoal);transform:translateY(-2px)}

/* ════════════════════════════
   PAGE 2 — OUR WORK
════════════════════════════ */
.work-hero{
  padding:9rem 5% 5rem;
  background:linear-gradient(135deg,var(--forest) 0%,var(--teal) 100%);
  position:relative;overflow:hidden;
}
.work-hero::after{content:'';position:absolute;bottom:-1px;left:0;right:0;height:80px;background:var(--warm-white);clip-path:ellipse(55% 100% at 50% 100%)}
.work-hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(2.5rem,5vw,4.5rem);font-weight:300;color:var(--cream);line-height:1.1;max-width:700px;margin-bottom:1rem}
.work-hero p{font-size:1rem;color:rgba(248,244,236,.7);max-width:520px;line-height:1.75}

.work-pillar{padding:5rem 5%;display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:center}
.work-pillar:nth-child(even){background:var(--cream);direction:rtl}
.work-pillar:nth-child(even)>*{direction:ltr}
.pillar-visual{height:360px;position:relative;overflow:hidden}
.pv-health{background:linear-gradient(145deg,#2d4a3a,#1a5c3a)}
.pv-water{background:linear-gradient(145deg,#1a3a5c,#1a6080)}
.pv-edu{background:linear-gradient(145deg,#3a2a1a,#7a4a1a)}
.pv-emp{background:linear-gradient(145deg,#2a3a1a,#4a6a1a)}
.pv-icon{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:8rem;opacity:.2}
.pv-label{position:absolute;bottom:1.5rem;left:1.5rem;font-family:'Cormorant Garamond',serif;font-size:1.4rem;font-style:italic;color:rgba(255,255,255,.6)}
.pillar-content .section-title{margin-bottom:1rem}
.pillar-highlights{margin-top:1.5rem;display:flex;flex-direction:column;gap:.6rem}
.ph-item{display:flex;align-items:flex-start;gap:.8rem;font-size:.87rem;line-height:1.6;color:var(--charcoal)}
.ph-item::before{content:'✓';color:var(--gold);font-weight:700;flex-shrink:0;margin-top:.05rem}

.timeline-section{padding:5rem 5%;background:var(--forest)}
.tl-header{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:3.5rem}
.tl-header .section-title{color:var(--cream)}
.tl-header .section-tag{color:var(--gold-light)}
.tl-scroll{display:flex;gap:2px;overflow-x:auto;padding-bottom:1rem;scrollbar-width:none}
.tl-scroll::-webkit-scrollbar{display:none}
.tl-card{min-width:200px;background:rgba(255,255,255,.05);padding:2rem 1.5rem;flex-shrink:0;border-top:2px solid transparent;transition:border-color .2s,background .2s}
.tl-card:hover{border-top-color:var(--gold);background:rgba(200,144,42,.1)}
.tl-year{font-family:'Cormorant Garamond',serif;font-size:2rem;font-weight:300;color:var(--gold-light);display:block;margin-bottom:.5rem}
.tl-pill{display:inline-block;font-size:.6rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);background:rgba(200,144,42,.15);padding:.15rem .5rem;margin-bottom:.6rem}
.tl-text{font-size:.8rem;line-height:1.65;color:rgba(248,244,236,.65)}

/* ════════════════════════════
   PAGE 3 — IMPACT
════════════════════════════ */
.impact-hero{
  padding:9rem 5% 6rem;
  background:var(--charcoal);
  position:relative;overflow:hidden;
}
.impact-hero::before{
  content:'';position:absolute;top:-30%;right:-10%;
  width:500px;height:500px;border-radius:50%;
  background:radial-gradient(circle,rgba(200,144,42,.12),transparent 70%);
}
.impact-hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(2.5rem,5vw,4.8rem);font-weight:300;color:var(--cream);line-height:1.08;margin-bottom:1rem}
.impact-hero h1 em{font-style:italic;color:var(--gold-light)}
.impact-hero p{font-size:1rem;color:rgba(248,244,236,.65);max-width:500px;line-height:1.75}

.impact-big-numbers{padding:5rem 5%;background:var(--warm-white)}
.ibn-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:3px;background:var(--border);margin-top:3rem}
.ibn-box{background:var(--warm-white);padding:3rem 2.5rem;text-align:center;transition:background .25s}
.ibn-box:hover{background:var(--cream)}
.ibn-num{font-family:'Cormorant Garamond',serif;font-size:4.5rem;font-weight:300;color:var(--forest);line-height:1;display:block}
.ibn-suffix{font-family:'Cormorant Garamond',serif;font-size:2.5rem;color:var(--gold)}
.ibn-label{font-size:.8rem;color:var(--muted);letter-spacing:.06em;text-transform:uppercase;margin-top:.6rem;line-height:1.5}

.stories-section{padding:5rem 5%;background:var(--cream)}
.stories-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:2rem;margin-top:3rem}
.story-card{background:var(--warm-white);padding:2.2rem;border-top:3px solid var(--gold)}
.story-card-icon{font-size:1.6rem;margin-bottom:1rem}
.story-card-title{font-family:'Cormorant Garamond',serif;font-size:1.25rem;font-weight:600;color:var(--forest);margin-bottom:.8rem}
.story-card-text{font-size:.85rem;line-height:1.75;color:var(--muted)}

.sdg-section{padding:5rem 5%;background:var(--forest)}
.sdg-grid{display:flex;flex-wrap:wrap;gap:1rem;margin-top:2rem}
.sdg-chip{padding:.6rem 1.2rem;border:1px solid rgba(200,144,42,.3);font-size:.78rem;color:rgba(248,244,236,.7);letter-spacing:.04em}
.sdg-chip span{color:var(--gold-light);font-weight:500}

/* ════════════════════════════
   PAGE 4 — PARTNER
════════════════════════════ */
.partner-hero{
  padding:9rem 5% 6rem;
  background:var(--cream);
  border-bottom:1px solid var(--border);
  position:relative;
}
.partner-hero::before{
  content:'Partner';
  position:absolute;right:5%;top:50%;transform:translateY(-50%);
  font-family:'Cormorant Garamond',serif;font-size:16rem;font-weight:600;
  color:transparent;-webkit-text-stroke:1px rgba(26,58,42,.06);
  line-height:1;pointer-events:none;white-space:nowrap;
}
.partner-hero h1{font-family:'Cormorant Garamond',serif;font-size:clamp(2.5rem,5vw,4.5rem);font-weight:300;color:var(--forest);line-height:1.1;max-width:680px;margin-bottom:1.2rem}
.partner-hero p{font-size:1rem;color:var(--muted);max-width:500px;line-height:1.78}

.why-partner{padding:5rem 5%;background:var(--warm-white)}
.wp-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:0;border:1px solid var(--border);margin-top:3rem}
.wp-card{padding:2.5rem 2rem;border-right:1px solid var(--border)}
.wp-card:last-child{border-right:none}
.wp-num{font-family:'Cormorant Garamond',serif;font-size:3.5rem;font-weight:300;color:var(--gold);opacity:.4;line-height:1;margin-bottom:.8rem}
.wp-title{font-family:'Cormorant Garamond',serif;font-size:1.2rem;font-weight:600;color:var(--forest);margin-bottom:.6rem}
.wp-text{font-size:.83rem;line-height:1.72;color:var(--muted)}

.ways-to-partner{padding:5rem 5%;background:var(--cream)}
.wtp-grid{display:grid;grid-template-columns:1fr 1fr;gap:3px;background:var(--border);margin-top:3rem}
.wtp-card{background:var(--cream);padding:3rem;transition:background .25s}
.wtp-card:hover{background:var(--gold-pale)}
.wtp-icon{font-size:2rem;margin-bottom:1.2rem}
.wtp-title{font-family:'Cormorant Garamond',serif;font-size:1.4rem;font-weight:600;color:var(--forest);margin-bottom:.8rem}
.wtp-text{font-size:.87rem;line-height:1.75;color:var(--muted)}

.testimonial-band{background:var(--forest);padding:5rem 5%;text-align:center}
.tb-quote{font-family:'Cormorant Garamond',serif;font-size:clamp(1.4rem,3vw,2.4rem);font-style:italic;font-weight:300;color:var(--cream);line-height:1.5;max-width:780px;margin:0 auto 1.5rem}
.tb-attr{font-size:.78rem;letter-spacing:.1em;text-transform:uppercase;color:rgba(200,144,42,.8)}

/* ════════════════════════════
   PAGE 5 — ABOUT
════════════════════════════ */
.about-hero{
  min-height:60vh;padding:9rem 5% 6rem;
  display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:5rem;
  background:var(--warm-white);
}
.about-hero-visual{height:420px;background:linear-gradient(145deg,var(--forest),var(--forest-mid));position:relative;overflow:hidden;display:flex;align-items:center;justify-content:center}
.about-hero-visual::before{content:'';position:absolute;inset:0;background:radial-gradient(circle at 30% 70%,rgba(200,144,42,.2),transparent)}
.about-mountain{font-size:12rem;opacity:.12;line-height:1}
.about-founded{position:absolute;bottom:1.5rem;right:1.5rem;background:var(--gold);padding:1rem 1.5rem;font-family:'Cormorant Garamond',serif;color:var(--forest)}
.about-founded strong{display:block;font-size:2.5rem;font-weight:600;line-height:1}
.about-founded span{font-size:.7rem;letter-spacing:.1em;text-transform:uppercase}

.about-founder{padding:5rem 5%;background:var(--cream)}
.af-grid{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start}
.wanjiku-story{background:var(--forest);padding:2.5rem;margin-top:2rem}
.wanjiku-story p{font-size:.9rem;line-height:1.8;color:rgba(248,244,236,.75)}
.wanjiku-story .ws-title{font-family:'Cormorant Garamond',serif;font-size:1.1rem;font-style:italic;color:var(--gold-light);margin-bottom:1rem}

.values-section{padding:5rem 5%;background:var(--warm-white)}
.val-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:0;border:1px solid var(--border);margin-top:3rem}
.val-card{padding:2rem 1.5rem;text-align:center;border-right:1px solid var(--border);transition:background .2s}
.val-card:last-child{border-right:none}
.val-card:hover{background:var(--cream)}
.val-icon{font-size:1.8rem;margin-bottom:1rem;display:block}
.val-name{font-family:'Cormorant Garamond',serif;font-size:1.1rem;font-weight:600;color:var(--forest);margin-bottom:.5rem}
.val-desc{font-size:.78rem;line-height:1.65;color:var(--muted)}

.team-section{padding:5rem 5%;background:var(--cream)}

/* ════════════════════════════
   PAGE 6 — ENQUIRY
════════════════════════════ */
.enquiry-layout{display:grid;grid-template-columns:1fr 1fr;min-height:100vh}
.enquiry-left{
  background:var(--forest);padding:8rem 5% 5rem;
  display:flex;flex-direction:column;justify-content:center;
  position:relative;overflow:hidden;
}
.enquiry-left::before{
  content:'';position:absolute;bottom:-15%;left:-15%;
  width:400px;height:400px;border-radius:50%;
  background:radial-gradient(circle,rgba(200,144,42,.15),transparent 70%);
}
.enquiry-left h1{font-family:'Cormorant Garamond',serif;font-size:clamp(2.2rem,4vw,3.8rem);font-weight:300;color:var(--cream);line-height:1.15;margin-bottom:1rem;position:relative;z-index:2}
.enquiry-left h1 em{font-style:italic;color:var(--gold-light)}
.enquiry-left p{font-size:.95rem;line-height:1.8;color:rgba(248,244,236,.65);max-width:380px;margin-bottom:2.5rem;position:relative;z-index:2}
.eq-info{display:flex;flex-direction:column;gap:1.2rem;position:relative;z-index:2}
.eq-info-item{display:flex;align-items:flex-start;gap:1rem}
.eq-info-icon{width:32px;height:32px;background:rgba(200,144,42,.2);display:flex;align-items:center;justify-content:center;font-size:.9rem;flex-shrink:0}
.eq-info-text{font-size:.85rem;color:rgba(248,244,236,.65);line-height:1.6}
.eq-info-text strong{display:block;color:var(--cream);font-size:.78rem;letter-spacing:.06em;text-transform:uppercase;margin-bottom:.2rem}

.enquiry-right{background:var(--warm-white);padding:8rem 5% 5rem;display:flex;flex-direction:column;justify-content:center}
.form-header{margin-bottom:2.5rem}
.form-header .section-title{margin-bottom:.5rem}
.form-header p{font-size:.9rem;color:var(--muted);line-height:1.7}

.enquiry-form{display:flex;flex-direction:column;gap:1.4rem}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:1.2rem}
.form-group{display:flex;flex-direction:column;gap:.4rem}
.form-label{font-size:.72rem;font-weight:500;letter-spacing:.1em;text-transform:uppercase;color:var(--forest)}
.form-label span{color:var(--gold);margin-left:.2rem}
.form-input,.form-select,.form-textarea{
  padding:.85rem 1rem;border:1.5px solid var(--border);
  font-family:'DM Sans',sans-serif;font-size:.9rem;color:var(--charcoal);
  background:var(--warm-white);transition:border-color .2s,box-shadow .2s;outline:none;
  width:100%;
}
.form-input:focus,.form-select:focus,.form-textarea:focus{border-color:var(--forest);box-shadow:0 0 0 3px rgba(26,58,42,.06)}
.form-input::placeholder,.form-textarea::placeholder{color:rgba(122,114,104,.5)}
.form-select{appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%237a7268' stroke-width='1.5' fill='none'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 1rem center;cursor:pointer}
.form-textarea{resize:vertical;min-height:130px}
.form-checkbox{display:flex;align-items:flex-start;gap:.8rem;cursor:pointer}
.form-checkbox input{width:16px;height:16px;accent-color:var(--forest);margin-top:.15rem;flex-shrink:0;cursor:pointer}
.form-checkbox-text{font-size:.82rem;line-height:1.65;color:var(--muted)}
.form-submit{
  padding:1.1rem 2.5rem;background:var(--forest);color:var(--cream);
  font-family:'DM Sans',sans-serif;font-size:.85rem;font-weight:500;
  letter-spacing:.06em;text-transform:uppercase;border:none;cursor:pointer;
  transition:background .2s,transform .15s;align-self:flex-start;
}
.form-submit:hover{background:var(--gold);transform:translateY(-2px)}
.form-submit:active{transform:translateY(0)}

/* success message */
.form-success{display:none;background:rgba(45,92,67,.08);border:1px solid rgba(45,92,67,.2);padding:1.5rem;margin-top:1rem;text-align:center}
.form-success p{font-size:.9rem;color:var(--forest);line-height:1.7}
.form-success .success-icon{font-size:2rem;display:block;margin-bottom:.5rem}

/* ══ FOOTER ══ */
footer{background:var(--charcoal);padding:4rem 5% 2rem}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:3rem;margin-bottom:3rem}
.footer-brand .nav-logo{color:var(--cream);cursor:pointer}
.footer-brand p{font-size:.82rem;line-height:1.72;color:rgba(248,244,236,.4);max-width:260px;margin-top:.8rem}
.footer-heading{font-size:.68rem;font-weight:500;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:1rem}
.footer-links{list-style:none;display:flex;flex-direction:column;gap:.55rem}
.footer-links a{font-size:.83rem;color:rgba(248,244,236,.45);text-decoration:none;transition:color .2s;cursor:pointer}
.footer-links a:hover{color:var(--cream)}
.footer-bottom{border-top:1px solid rgba(255,255,255,.07);padding-top:1.5rem;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1rem}
.footer-bottom p{font-size:.75rem;color:rgba(248,244,236,.3)}

/* ══ RESPONSIVE ══ */
@media(max-width:900px){
  .home-hero,.work-pillar,.hi-grid,.af-grid,.partner-hero::before,.about-hero,.enquiry-layout{grid-template-columns:1fr}
  .home-hero-right,.about-hero-visual{display:none}
  .work-pillar:nth-child(even){direction:ltr}
  .home-pillars,.ibn-grid,.stories-grid,.wp-grid,.val-grid,.footer-grid{grid-template-columns:1fr 1fr}
  .wtp-grid,.form-row{grid-template-columns:1fr}
  nav .nav-links{display:none}
  .hero-stat-grid{grid-template-columns:1fr 1fr}
  .enquiry-left{padding-top:6rem}
  .enquiry-right{padding-top:4rem}
}
@media(max-width:600px){
  .home-pillars,.ibn-grid,.stories-grid,.wp-grid,.val-grid,.footer-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<!-- ══ NAV ══ -->
<nav>
  <a class="nav-logo" onclick="showPage('home')">
    Wangui Ngirici Foundation
    <span>A Better Kirinyaga · One Life at a Time</span>
  </a>
  <ul class="nav-links">
    <li><a onclick="showPage('home')" id="nav-home" class="active">Home</a></li>
    <li><a onclick="showPage('work')" id="nav-work">Our Work</a></li>
    <li><a onclick="showPage('impact')" id="nav-impact">Impact</a></li>
    <li><a onclick="showPage('partner')" id="nav-partner">Partner</a></li>
    <li><a onclick="showPage('about')" id="nav-about">About</a></li>
  </ul>
  <button class="nav-cta" onclick="showPage('enquiry')">Get in Touch</button>
</nav>

<!-- ════════════════════════════
     PAGE 1: HOME
════════════════════════════ -->
<div id="page-home" class="page active">

  <div class="home-hero">
    <div class="home-hero-left">
      <div class="hero-eyebrow">Kirinyaga County, Kenya · Est. 2010</div>
      <h1>A Better Kirinyaga,<br><em>One Life at a Time</em></h1>
      <p class="hero-sub">We empower communities through sustainable interventions in health, clean water, education, and economic empowerment — creating lasting change at the foot of Mt. Kirinyaga since 2010.</p>
      <div class="hero-actions">
        <button class="btn-primary" onclick="showPage('partner')">Become a Partner</button>
        <button class="btn-outline" style="border-color:rgba(248,244,236,.4);color:var(--cream);" onclick="showPage('about')">Our Story</button>
      </div>
    </div>
    <div class="home-hero-right">
      <div class="hero-stat-grid">
        <div class="hero-stat">
          <span class="hero-stat-num">15+</span>
          <span class="hero-stat-label">Years of sustained community impact</span>
        </div>
        <div class="hero-stat">
          <span class="hero-stat-num">2,500</span>
          <span class="hero-stat-label">Households reached in COVID response</span>
        </div>
        <div class="hero-stat">
          <span class="hero-stat-num">60+</span>
          <span class="hero-stat-label">Youth enterprises funded & operating</span>
        </div>
        <div class="hero-stat">
          <span class="hero-stat-num">4</span>
          <span class="hero-stat-label">Core pillars of community development</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Pillars Preview -->
  <div class="home-pillars">
    <div class="hp-card" onclick="showPage('work')">
      <span class="hp-icon">🏥</span>
      <div class="hp-name">Health</div>
      <p class="hp-desc">Free medical camps, cancer screenings, and wheelchairs for those who need them most.</p>
    </div>
    <div class="hp-card" onclick="showPage('work')">
      <span class="hp-icon">💧</span>
      <div class="hp-name">Water</div>
      <p class="hp-desc">Borehole renovation and piped water projects bringing clean water closer to every home.</p>
    </div>
    <div class="hp-card" onclick="showPage('work')">
      <span class="hp-icon">📚</span>
      <div class="hp-name">Education</div>
      <p class="hp-desc">Bursaries, scholarships, and sanitary support enabling children to stay in school.</p>
    </div>
    <div class="hp-card" onclick="showPage('work')">
      <span class="hp-icon">🌱</span>
      <div class="hp-name">Empowerment</div>
      <p class="hp-desc">Youth enterprises, women's leadership, and farmer training creating lasting livelihoods.</p>
    </div>
  </div>

  <!-- Impact Numbers -->
  <div class="home-impact">
    <div class="hi-grid">
      <div>
        <span class="section-tag">Our Reach</span>
        <h2 class="section-title">Measurable results in Kirinyaga's most underserved communities</h2>
        <p class="section-body">From the first medical camp in 2016 to the Vijana na Biashara Fund in 2024, every programme we run is designed to deliver results that outlast our involvement.</p>
        <br>
        <button class="btn-dark" onclick="showPage('impact')">View Full Impact Report</button>
      </div>
      <div class="hi-nums">
        <div class="hi-num">
          <span class="hi-big">100</span>
          <div class="hi-small">Farmers trained in climate-smart agriculture</div>
        </div>
        <div class="hi-num">
          <span class="hi-big">85%</span>
          <div class="hi-small">Youth enterprises still running after one year</div>
        </div>
        <div class="hi-num">
          <span class="hi-big">50</span>
          <div class="hi-small">Women trained in governance & leadership</div>
        </div>
        <div class="hi-num">
          <span class="hi-big">30</span>
          <div class="hi-small">Youth leaders in Champions of Change cohort</div>
        </div>
      </div>
    </div>
  </div>

  <!-- CTA Band -->
  <div class="home-cta-band">
    <h2>Join us in building a healthier, more prosperous Kirinyaga.</h2>
    <button class="btn-forest" onclick="showPage('enquiry')">Partner With Us Today</button>
  </div>

  <!-- Footer -->
  <footer>
    <div class="footer-grid">
      <div class="footer-brand">
        <a class="nav-logo" onclick="showPage('home')">Wangui Ngirici Foundation<span>A Better Kirinyaga · One Life at a Time</span></a>
        <p>Empowering communities in Kirinyaga County through sustainable interventions in health, water, education, and community development since 2010.</p>
      </div>
      <div>
        <div class="footer-heading">Navigate</div>
        <ul class="footer-links">
          <li><a onclick="showPage('home')">Home</a></li>
          <li><a onclick="showPage('work')">Our Work</a></li>
          <li><a onclick="showPage('impact')">Impact</a></li>
          <li><a onclick="showPage('partner')">Partner</a></li>
          <li><a onclick="showPage('about')">About</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-heading">Pillars</div>
        <ul class="footer-links">
          <li><a onclick="showPage('work')">Health</a></li>
          <li><a onclick="showPage('work')">Water</a></li>
          <li><a onclick="showPage('work')">Education</a></li>
          <li><a onclick="showPage('work')">Community Empowerment</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-heading">Contact</div>
        <ul class="footer-links">
          <li><a onclick="showPage('enquiry')">Send an Enquiry</a></li>
          <li><a>info@wanguingirici.org</a></li>
          <li><a>Kirinyaga County, Kenya</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2025 Wangui Ngirici Foundation. All rights reserved.</p>
      <p>Kirinyaga County, Kenya</p>
    </div>
  </footer>
</div>

<!-- ════════════════════════════
     PAGE 2: OUR WORK
════════════════════════════ -->
<div id="page-work" class="page">

  <div class="work-hero">
    <span class="section-tag" style="color:var(--gold-light)">What We Do</span>
    <h1>Four pillars.<br>One promise.</h1>
    <p>Since 2010, we have delivered tangible, sustainable impact across Kirinyaga County through interconnected programmes in health, water, education, and community empowerment.</p>
  </div>

  <!-- Health -->
  <div class="work-pillar" style="padding-top:5rem">
    <div class="pillar-visual pv-health">
      <div class="pv-icon">🏥</div>
      <div class="pv-label">Health &amp; Wellbeing</div>
    </div>
    <div class="pillar-content">
      <span class="section-tag">Pillar 01</span>
      <h2 class="section-title">Health</h2>
      <p class="section-body">We organise regular medical camps across Kirinyaga, bringing qualified doctors and specialist care directly to communities that cannot easily access hospitals or afford consultations.</p>
      <div class="pillar-highlights">
        <div class="ph-item">Free medical consultations with qualified doctors at no cost to patients</div>
        <div class="ph-item">Free medication dispensed on-site at every medical camp</div>
        <div class="ph-item">Cancer screenings — cervical, breast, and prostate — for early detection</div>
        <div class="ph-item">Wheelchairs distributed to individuals with mobility challenges</div>
        <div class="ph-item">Paediatric care and specialised child health services</div>
        <div class="ph-item">COVID-19 response: masks, handwashing stations, food packs to 2,500 households</div>
      </div>
    </div>
  </div>

  <!-- Water -->
  <div class="work-pillar">
    <div class="pillar-visual pv-water">
      <div class="pv-icon">💧</div>
      <div class="pv-label">Clean Water Access</div>
    </div>
    <div class="pillar-content">
      <span class="section-tag">Pillar 02</span>
      <h2 class="section-title">Water</h2>
      <p class="section-body">Clean water is the foundation of health and dignity. We support community-led water projects that bring safe, reliable water closer to homes and schools — reducing the burden especially on women and children.</p>
      <div class="pillar-highlights">
        <div class="ph-item">Supply of pipes to bring piped water directly to homesteads</div>
        <div class="ph-item">Borehole renovation at Ciagiini Primary School — now serving students and the surrounding community</div>
        <div class="ph-item">Borehole renovation at Ndindiruku Primary School — clean water for pupils year-round</div>
        <div class="ph-item">Community ownership model ensuring long-term maintenance and sustainability</div>
      </div>
    </div>
  </div>

  <!-- Education -->
  <div class="work-pillar">
    <div class="pillar-visual pv-edu">
      <div class="pv-icon">📚</div>
      <div class="pv-label">Education &amp; Futures</div>
    </div>
    <div class="pillar-content">
      <span class="section-tag">Pillar 03</span>
      <h2 class="section-title">Education</h2>
      <p class="section-body">We believe every bright child deserves a future, regardless of where they are born. From the first bursaries in 2010, we now support learners from early childhood through vocational training into dignified livelihoods.</p>
      <div class="pillar-highlights">
        <div class="ph-item">Education bursaries awarded annually to bright students from humble backgrounds</div>
        <div class="ph-item">Sanitary towel programme in 10+ primary schools improving girls' attendance</div>
        <div class="ph-item">Remote learning support during COVID-19 school disruptions</div>
        <div class="ph-item">Vocational training pathways for school leavers transitioning to work</div>
      </div>
    </div>
  </div>

  <!-- Empowerment -->
  <div class="work-pillar">
    <div class="pillar-visual pv-emp">
      <div class="pv-icon">🌱</div>
      <div class="pv-label">Community Empowerment</div>
    </div>
    <div class="pillar-content">
      <span class="section-tag">Pillar 04</span>
      <h2 class="section-title">Community Empowerment</h2>
      <p class="section-body">Lasting change requires economic agency. We invest in the entrepreneurial potential of Kirinyaga's youth and women, creating diversified household incomes and pathways out of subsistence agriculture.</p>
      <div class="pillar-highlights">
        <div class="ph-item">Kilimo Biashara: 100 smallholder farmers trained in climate-smart agriculture (2018)</div>
        <div class="ph-item">Champions of Change: 30-member youth leadership programme (2019)</div>
        <div class="ph-item">Women Leading Tomorrow Circles: 50 women trained in governance &amp; public speaking (2023)</div>
        <div class="ph-item">Vijana na Biashara Fund: seed capital to 60 youth enterprises, 85% still operating (2024)</div>
      </div>
    </div>
  </div>

  <!-- Timeline -->
  <div class="timeline-section">
    <div class="tl-header">
      <div>
        <span class="section-tag" style="color:var(--gold-light)">Our Journey</span>
        <h2 class="section-title">Milestones 2010 – 2024</h2>
      </div>
    </div>
    <div class="tl-scroll">
      <div class="tl-card"><span class="tl-year">2010</span><span class="tl-pill">Education</span><p class="tl-text">Foundation established. First 15 bursaries awarded across Kirinyaga County.</p></div>
      <div class="tl-card"><span class="tl-year">2014</span><span class="tl-pill">Education</span><p class="tl-text">Sanitary towel programme launched in 10 primary schools, boosting girls' enrollment.</p></div>
      <div class="tl-card"><span class="tl-year">2016</span><span class="tl-pill">Health</span><p class="tl-text">First medical camp rolled out countywide — free consultations, medicine, cancer screening, wheelchairs.</p></div>
      <div class="tl-card"><span class="tl-year">2018</span><span class="tl-pill">Economic</span><p class="tl-text">Kilimo Biashara pilot: 100 farmers trained in climate-smart agriculture.</p></div>
      <div class="tl-card"><span class="tl-year">2019</span><span class="tl-pill">Leadership</span><p class="tl-text">Champions of Change launched — first cohort of 30 youth leaders.</p></div>
      <div class="tl-card"><span class="tl-year">2020</span><span class="tl-pill">Health</span><p class="tl-text">COVID-19 response: 2,500 households reached with essentials and remote learning support.</p></div>
      <div class="tl-card"><span class="tl-year">2023</span><span class="tl-pill">Leadership</span><p class="tl-text">Women Leading Tomorrow Circles: 50 women trained in governance &amp; public speaking.</p></div>
      <div class="tl-card"><span class="tl-year">2024</span><span class="tl-pill">Economic</span><p class="tl-text">Vijana na Biashara Fund: seed capital to 60 youth enterprises, 85% operational after 1 year.</p></div>
    </div>
  </div>

  <footer>
    <div class="footer-grid">
      <div class="footer-brand"><a class="nav-logo" onclick="showPage('home')">Wangui Ngirici Foundation<span>A Better Kirinyaga · One Life at a Time</span></a><p>Empowering communities in Kirinyaga County through sustainable interventions since 2010.</p></div>
      <div><div class="footer-heading">Navigate</div><ul class="footer-links"><li><a onclick="showPage('home')">Home</a></li><li><a onclick="showPage('work')">Our Work</a></li><li><a onclick="showPage('impact')">Impact</a></li><li><a onclick="showPage('partner')">Partner</a></li><li><a onclick="showPage('about')">About</a></li></ul></div>
      <div><div class="footer-heading">Pillars</div><ul class="footer-links"><li><a>Health</a></li><li><a>Water</a></li><li><a>Education</a></li><li><a>Empowerment</a></li></ul></div>
      <div><div class="footer-heading">Contact</div><ul class="footer-links"><li><a onclick="showPage('enquiry')">Send an Enquiry</a></li><li><a>info@wanguingirici.org</a></li><li><a>Kirinyaga County, Kenya</a></li></ul></div>
    </div>
    <div class="footer-bottom"><p>© 2025 Wangui Ngirici Foundation. All rights reserved.</p><p>Kirinyaga County, Kenya</p></div>
  </footer>
</div>

<!-- ════════════════════════════
     PAGE 3: IMPACT
════════════════════════════ -->
<div id="page-impact" class="page">

  <div class="impact-hero">
    <span class="section-tag" style="color:var(--gold-light)">Our Impact</span>
    <h1>Numbers that<br><em>tell a human story</em></h1>
    <p>Every statistic below represents a family, a child, a woman, a young entrepreneur — whose life is measurably different because of community-driven action in Kirinyaga County.</p>
  </div>

  <div class="impact-big-numbers">
    <span class="section-tag">By the Numbers</span>
    <h2 class="section-title">The reach of our four pillars</h2>
    <div class="ibn-grid">
      <div class="ibn-box">
        <span class="ibn-num">2<span class="ibn-suffix">,500</span></span>
        <div class="ibn-label">Households reached during COVID-19 with food, masks & hygiene supplies</div>
      </div>
      <div class="ibn-box">
        <span class="ibn-num">100<span class="ibn-suffix">+</span></span>
        <div class="ibn-label">Smallholder farmers trained in climate-smart, income-generating agriculture</div>
      </div>
      <div class="ibn-box">
        <span class="ibn-num">60<span class="ibn-suffix">+</span></span>
        <div class="ibn-label">Youth-led enterprises funded through the Vijana na Biashara Fund</div>
      </div>
      <div class="ibn-box">
        <span class="ibn-num">85<span class="ibn-suffix">%</span></span>
        <div class="ibn-label">Youth enterprises still operating and generating income after one full year</div>
      </div>
      <div class="ibn-box">
        <span class="ibn-num">50<span class="ibn-suffix">+</span></span>
        <div class="ibn-label">Women leaders trained in public speaking and community governance</div>
      </div>
      <div class="ibn-box">
        <span class="ibn-num">30<span class="ibn-suffix">+</span></span>
        <div class="ibn-label">Youth leaders graduated from Champions of Change mentorship</div>
      </div>
    </div>
  </div>

  <div class="stories-section">
    <span class="section-tag">Programme Stories</span>
    <h2 class="section-title">Impact across all four pillars</h2>
    <div class="stories-grid">
      <div class="story-card">
        <div class="story-card-icon">🏥</div>
        <div class="story-card-title">Medical Camps (2016–present)</div>
        <p class="story-card-text">Our roving medical camps have brought free consultations, medicine, cancer screenings (cervical, breast, prostate), and wheelchairs to the most remote corners of Kirinyaga — communities where the nearest hospital is hours away and healthcare costs are prohibitive.</p>
      </div>
      <div class="story-card">
        <div class="story-card-icon">💧</div>
        <div class="story-card-title">School Borehole Renovation</div>
        <p class="story-card-text">Renovated boreholes at Ciagiini and Ndindiruku Primary Schools now serve hundreds of children daily with clean, reliable water — reducing absenteeism caused by waterborne illness and freeing families from long water-collection journeys.</p>
      </div>
      <div class="story-card">
        <div class="story-card-icon">🎓</div>
        <div class="story-card-title">Education Bursaries (2010–present)</div>
        <p class="story-card-text">Since our founding year, we have awarded bursaries to deserving students across Kirinyaga County — from primary to vocational level — ensuring financial hardship never stands between a bright child and their future.</p>
      </div>
      <div class="story-card">
        <div class="story-card-icon">👩</div>
        <div class="story-card-title">Women Leading Tomorrow (2023)</div>
        <p class="story-card-text">50 women across Kirinyaga completed an intensive training in public speaking, civic leadership, and community governance — building a new generation of female voices in local decision-making.</p>
      </div>
      <div class="story-card">
        <div class="story-card-icon">🛒</div>
        <div class="story-card-title">Vijana na Biashara Fund (2024)</div>
        <p class="story-card-text">Seed capital disbursed to 60 youth-led enterprises in retail, agriculture, services, and technology. With mentorship and follow-up support, 85% remain operational after their first year — a strong indicator of sustainable economic change.</p>
      </div>
      <div class="story-card">
        <div class="story-card-icon">🌾</div>
        <div class="story-card-title">Kilimo Biashara (2018)</div>
        <p class="story-card-text">100 smallholder farmers trained in climate-smart agriculture techniques that boost yields, reduce input costs, and diversify household income — transforming subsistence farming into a genuine livelihood.</p>
      </div>
    </div>
  </div>

  <div class="sdg-section">
    <span class="section-tag" style="color:var(--gold-light)">Global Alignment</span>
    <h2 class="section-title" style="color:var(--cream)">Aligned with the UN Sustainable Development Goals</h2>
    <div class="sdg-grid">
      <div class="sdg-chip"><span>SDG 3</span> — Good Health &amp; Well-Being</div>
      <div class="sdg-chip"><span>SDG 4</span> — Quality Education</div>
      <div class="sdg-chip"><span>SDG 5</span> — Gender Equality</div>
      <div class="sdg-chip"><span>SDG 6</span> — Clean Water &amp; Sanitation</div>
      <div class="sdg-chip"><span>SDG 8</span> — Decent Work &amp; Economic Growth</div>
      <div class="sdg-chip"><span>SDG 10</span> — Reduced Inequalities</div>
      <div class="sdg-chip"><span>SDG 13</span> — Climate Action</div>
      <div class="sdg-chip"><span>SDG 17</span> — Partnerships for the Goals</div>
    </div>
    <br><br>
    <button class="btn-primary" onclick="showPage('partner')">Partner With Us</button>
  </div>

  <footer>
    <div class="footer-grid">
      <div class="footer-brand"><a class="nav-logo" onclick="showPage('home')">Wangui Ngirici Foundation<span>A Better Kirinyaga · One Life at a Time</span></a><p>Empowering communities in Kirinyaga County through sustainable interventions since 2010.</p></div>
      <div><div class="footer-heading">Navigate</div><ul class="footer-links"><li><a onclick="showPage('home')">Home</a></li><li><a onclick="showPage('work')">Our Work</a></li><li><a onclick="showPage('impact')">Impact</a></li><li><a onclick="showPage('partner')">Partner</a></li><li><a onclick="showPage('about')">About</a></li></ul></div>
      <div><div class="footer-heading">Pillars</div><ul class="footer-links"><li><a>Health</a></li><li><a>Water</a></li><li><a>Education</a></li><li><a>Empowerment</a></li></ul></div>
      <div><div class="footer-heading">Contact</div><ul class="footer-links"><li><a onclick="showPage('enquiry')">Send an Enquiry</a></li><li><a>info@wanguingirici.org</a></li><li><a>Kirinyaga County, Kenya</a></li></ul></div>
    </div>
    <div class="footer-bottom"><p>© 2025 Wangui Ngirici Foundation. All rights reserved.</p><p>Kirinyaga County, Kenya</p></div>
  </footer>
</div>

<!-- ════════════════════════════
     PAGE 4: PARTNER
════════════════════════════ -->
<div id="page-partner" class="page">

  <div class="partner-hero">
    <span class="section-tag">Partnership</span>
    <h1>Scale what already works.<br>Partner with us.</h1>
    <p>The Wangui Ngirici Foundation invites corporations, development partners, foundations, and individuals to join us as sponsors, donors, or strategic collaborators — and help bring a better Kirinyaga within reach for thousands more lives.</p>
    <br>
    <div style="display:flex;gap:1rem;flex-wrap:wrap">
      <button class="btn-primary" onclick="showPage('enquiry')">Start a Conversation</button>
      <button class="btn-outline" onclick="showPage('impact')">See Our Impact</button>
    </div>
  </div>

  <div class="why-partner">
    <span class="section-tag">Why Partner With Us</span>
    <h2 class="section-title">A foundation built on results</h2>
    <div class="wp-grid">
      <div class="wp-card">
        <div class="wp-num">01</div>
        <div class="wp-title">Proven Track Record</div>
        <p class="wp-text">Fifteen years of measurable outcomes — from 2,500 COVID-19 households reached to an 85% youth enterprise survival rate — demonstrate that our programmes work.</p>
      </div>
      <div class="wp-card">
        <div class="wp-num">02</div>
        <div class="wp-title">Community-Rooted</div>
        <p class="wp-text">Every programme is designed with and for Kirinyaga communities. Our community ownership model ensures your contribution creates change that lasts long after the funding ends.</p>
      </div>
      <div class="wp-card">
        <div class="wp-num">03</div>
        <div class="wp-title">SDG Aligned</div>
        <p class="wp-text">Our work directly advances eight UN Sustainable Development Goals, offering partners clear alignment with global ESG and CSR frameworks — and a credible story to tell stakeholders.</p>
      </div>
    </div>
  </div>

  <div class="ways-to-partner">
    <span class="section-tag">How to Partner</span>
    <h2 class="section-title">Choose how you want to create change</h2>
    <div class="wtp-grid">
      <div class="wtp-card">
        <div class="wtp-icon">💊</div>
        <div class="wtp-title">Fund a Medical Camp</div>
        <p class="wtp-text">Sponsor a full medical camp — covering doctors, medication, cancer screening equipment, and logistics — bringing free healthcare to hundreds of patients in a single day. Your brand is acknowledged at the camp and in all associated communications.</p>
      </div>
      <div class="wtp-card">
        <div class="wtp-icon">🚰</div>
        <div class="wtp-title">Invest in Water Infrastructure</div>
        <p class="wtp-text">Finance borehole renovation or pipe supply projects that serve entire schools and surrounding communities with clean water for years to come. A named plaque at each installation recognises your contribution.</p>
      </div>
      <div class="wtp-card">
        <div class="wtp-icon">🎓</div>
        <div class="wtp-title">Sponsor Education Bursaries</div>
        <p class="wtp-text">Fund one or more annual bursaries for bright students from humble backgrounds. Sponsors receive a progress report on their sponsored student and can attend our annual bursary ceremony.</p>
      </div>
      <div class="wtp-card">
        <div class="wtp-icon">🌱</div>
        <div class="wtp-title">Back Empowerment Programmes</div>
        <p class="wtp-text">Support Vijana na Biashara, Women Leading Tomorrow, or Kilimo Biashara — programmes that create lasting economic agency for youth, women, and smallholder farmers across Kirinyaga.</p>
      </div>
    </div>
  </div>

  <div class="testimonial-band">
    <p class="tb-quote">"Together, we can scale our impact and bring a better Kirinyaga within reach for thousands more lives. Every contribution matters — large or small."</p>
    <div class="tb-attr">— Wangui Ngirici, Founder</div>
    <br><br>
    <button class="btn-primary" onclick="showPage('enquiry')">Get in Touch</button>
  </div>

  <footer>
    <div class="footer-grid">
      <div class="footer-brand"><a class="nav-logo" onclick="showPage('home')">Wangui Ngirici Foundation<span>A Better Kirinyaga · One Life at a Time</span></a><p>Empowering communities in Kirinyaga County through sustainable interventions since 2010.</p></div>
      <div><div class="footer-heading">Navigate</div><ul class="footer-links"><li><a onclick="showPage('home')">Home</a></li><li><a onclick="showPage('work')">Our Work</a></li><li><a onclick="showPage('impact')">Impact</a></li><li><a onclick="showPage('partner')">Partner</a></li><li><a onclick="showPage('about')">About</a></li></ul></div>
      <div><div class="footer-heading">Partner</div><ul class="footer-links"><li><a>Medical Camps</a></li><li><a>Water Infrastructure</a></li><li><a>Education Bursaries</a></li><li><a>Empowerment Programmes</a></li></ul></div>
      <div><div class="footer-heading">Contact</div><ul class="footer-links"><li><a onclick="showPage('enquiry')">Send an Enquiry</a></li><li><a>info@wanguingirici.org</a></li><li><a>Kirinyaga County, Kenya</a></li></ul></div>
    </div>
    <div class="footer-bottom"><p>© 2025 Wangui Ngirici Foundation. All rights reserved.</p><p>Kirinyaga County, Kenya</p></div>
  </footer>
</div>

<!-- ════════════════════════════
     PAGE 5: ABOUT
════════════════════════════ -->
<div id="page-about" class="page">

  <div class="about-hero">
    <div>
      <span class="section-tag">About the Foundation</span>
      <h1 class="section-title" style="font-size:clamp(2rem,4vw,3.5rem)">Born from compassion.<br>Built for community.</h1>
      <p class="section-body">In the rolling hills of Kirinyaga County, beneath the watchful eye of Mt. Kirinyaga, the Wangui Ngirici Foundation has spent fifteen years turning one moment of compassion into a movement for lasting change.</p>
      <br>
      <p class="section-body">What started with a broken borehole, a box of medicines, and a small medical camp has grown into a multi-pillar organisation reaching thousands of families across the county every year.</p>
    </div>
    <div class="about-hero-visual">
      <div class="about-mountain">🏔</div>
      <div class="about-founded">
        <strong>2010</strong>
        <span>Year Founded</span>
      </div>
    </div>
  </div>

  <div class="about-founder">
    <div class="af-grid">
      <div>
        <span class="section-tag">The Founding Story</span>
        <h2 class="section-title">One girl changed everything</h2>
        <p class="section-body">Wangui Ngirici grew up witnessing the challenges of Kirinyaga firsthand — mothers walking for miles with jerrycans, children missing school due to waterborne illnesses, families unable to afford even basic medical care.</p>
        <br>
        <p class="section-body">In 2009, she met Wanjiku at a local health centre — a girl barely eight years old, severely dehydrated, carried for hours by her mother to a clinic that had no medicine. The family could not afford treatment. That moment became the turning point.</p>
        <br>
        <p class="section-body">Wangui began by mobilising friends and neighbours to provide immediate help — collecting medicines, repairing a borehole, organising a small medical camp. By 2010, that effort had a name: the Wangui Ngirici Foundation.</p>
      </div>
      <div>
        <div class="wanjiku-story">
          <div class="ws-title">"No child in Kirinyaga should suffer simply because they lack access to clean water or basic healthcare."</div>
          <p>Wanjiku's story was not unique — it was the story of thousands of children across Kirinyaga County. But it was her eyes — innocent, filled with pain, yet still trying to smile — that turned a feeling into a foundation.</p>
        </div>
        <br>
        <div style="background:var(--cream);padding:2rem">
          <span class="section-tag">Our Geographic Focus</span>
          <p style="font-size:.9rem;line-height:1.75;color:var(--muted)">All of our programmes operate within <strong style="color:var(--forest)">Kirinyaga County, Kenya</strong> — a region of tremendous natural beauty and human potential, where targeted investment in health, water, education, and economic empowerment creates the greatest change per shilling.</p>
        </div>
      </div>
    </div>
  </div>

  <!-- Vision & Mission -->
  <div style="display:grid;grid-template-columns:1fr 1fr;gap:3px;background:var(--border)">
    <div style="background:var(--forest);padding:4rem 5%">
      <span class="section-tag" style="color:var(--gold-light)">Vision</span>
      <h2 class="section-title" style="color:var(--cream)">A Kirinyaga where every resident can thrive</h2>
      <p style="font-size:.95rem;line-height:1.8;color:rgba(248,244,236,.68)">A healthier, better-educated, and self-reliant Kirinyaga where every resident has the opportunity to thrive with dignity and hope.</p>
    </div>
    <div style="background:var(--cream);padding:4rem 5%">
      <span class="section-tag">Mission</span>
      <h2 class="section-title">Sustainable change, one life at a time</h2>
      <p class="section-body">To empower communities in Kirinyaga County through sustainable, targeted interventions in health, water, education, and community development — fostering long-term resilience and inclusive growth.</p>
    </div>
  </div>

  <!-- Values -->
  <div class="values-section">
    <span class="section-tag">Our Core Values</span>
    <h2 class="section-title">What we stand for</h2>
    <div class="val-grid">
      <div class="val-card">
        <span class="val-icon">❤️</span>
        <div class="val-name">Compassion</div>
        <p class="val-desc">Every decision begins with empathy for the people we serve and the communities we work within.</p>
      </div>
      <div class="val-card">
        <span class="val-icon">⚖️</span>
        <div class="val-name">Integrity</div>
        <p class="val-desc">We operate with full transparency, accountability, and honesty in all our partnerships and programmes.</p>
      </div>
      <div class="val-card">
        <span class="val-icon">♻️</span>
        <div class="val-name">Sustainability</div>
        <p class="val-desc">We design interventions that communities can own, maintain, and build upon long after our involvement.</p>
      </div>
      <div class="val-card">
        <span class="val-icon">🤲</span>
        <div class="val-name">Community Ownership</div>
        <p class="val-desc">Real change is driven from within. We enable and amplify community voices, agency, and leadership.</p>
      </div>
      <div class="val-card">
        <span class="val-icon">🏆</span>
        <div class="val-name">Excellence</div>
        <p class="val-desc">We hold ourselves to the highest standards in programme quality, impact measurement, and partner reporting.</p>
      </div>
    </div>
    <br><br>
    <button class="btn-dark" onclick="showPage('enquiry')">Partner With Us</button>
  </div>

  <footer>
    <div class="footer-grid">
      <div class="footer-brand"><a class="nav-logo" onclick="showPage('home')">Wangui Ngirici Foundation<span>A Better Kirinyaga · One Life at a Time</span></a><p>Empowering communities in Kirinyaga County through sustainable interventions since 2010.</p></div>
      <div><div class="footer-heading">Navigate</div><ul class="footer-links"><li><a onclick="showPage('home')">Home</a></li><li><a onclick="showPage('work')">Our Work</a></li><li><a onclick="showPage('impact')">Impact</a></li><li><a onclick="showPage('partner')">Partner</a></li><li><a onclick="showPage('about')">About</a></li></ul></div>
      <div><div class="footer-heading">Foundation</div><ul class="footer-links"><li><a>Our Story</a></li><li><a>Vision &amp; Mission</a></li><li><a>Core Values</a></li></ul></div>
      <div><div class="footer-heading">Contact</div><ul class="footer-links"><li><a onclick="showPage('enquiry')">Send an Enquiry</a></li><li><a>info@wanguingirici.org</a></li><li><a>Kirinyaga County, Kenya</a></li></ul></div>
    </div>
    <div class="footer-bottom"><p>© 2025 Wangui Ngirici Foundation. All rights reserved.</p><p>Kirinyaga County, Kenya</p></div>
  </footer>
</div>

<!-- ════════════════════════════
     PAGE 6: ENQUIRY
════════════════════════════ -->
<div id="page-enquiry" class="page">
  <div class="enquiry-layout">

    <!-- Left panel -->
    <div class="enquiry-left">
      <span class="section-tag" style="color:var(--gold-light)">Get in Touch</span>
      <h1>Let's build a better<br><em>Kirinyaga together</em></h1>
      <p>Whether you are a corporation exploring CSR partnership, a foundation seeking a credible implementing organisation, or an individual who wants to give — we would love to hear from you.</p>

      <div class="eq-info">
        <div class="eq-info-item">
          <div class="eq-info-icon">📍</div>
          <div class="eq-info-text">
            <strong>Location</strong>
            Kirinyaga County, Kenya
          </div>
        </div>
        <div class="eq-info-item">
          <div class="eq-info-icon">✉️</div>
          <div class="eq-info-text">
            <strong>Email</strong>
            info@wanguingirici.org
          </div>
        </div>
        <div class="eq-info-item">
          <div class="eq-info-icon">⏱</div>
          <div class="eq-info-text">
            <strong>Response Time</strong>
            We respond to all enquiries within 48 hours
          </div>
        </div>
        <div class="eq-info-item">
          <div class="eq-info-icon">🤝</div>
          <div class="eq-info-text">
            <strong>Partnership Types</strong>
            Corporate sponsors · Development partners · Individual donors · Strategic collaborators
          </div>
        </div>
      </div>
    </div>

    <!-- Right panel — form -->
    <div class="enquiry-right">
      <div class="form-header">
        <span class="section-tag">Enquiry Form</span>
        <h2 class="section-title">Tell us about yourself</h2>
        <p>Fill in the form below and a member of our partnerships team will be in touch within 48 hours.</p>
      </div>

      <form class="enquiry-form" id="enquiryForm" action="https://formspree.io/f/mykbwzby" method="POST">
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">First Name <span>*</span></label>
            <input class="form-input" type="text" name="first_name" placeholder="Jane" required>
          </div>
          <div class="form-group">
            <label class="form-label">Last Name <span>*</span></label>
            <input class="form-input" type="text" name="last_name" placeholder="Wanjiku" required>
          </div>
        </div>

        <div class="form-group">
          <label class="form-label">Email Address <span>*</span></label>
          <input class="form-input" type="email" name="email" placeholder="jane@organisation.org" required>
        </div>

        <div class="form-group">
          <label class="form-label">Phone Number</label>
          <input class="form-input" type="tel" name="phone" placeholder="+254 700 000 000">
        </div>

        <div class="form-group">
          <label class="form-label">Organisation / Company</label>
          <input class="form-input" type="text" name="organisation" placeholder="Your organisation name">
        </div>

        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Type of Enquiry <span>*</span></label>
            <select class="form-select" name="enquiry_type" required>
              <option value="" disabled selected>Select type</option>
              <option>Corporate Partnership / CSR</option>
              <option>Foundation / Development Partner</option>
              <option>Individual Donation</option>
              <option>Education Bursary Sponsorship</option>
              <option>Medical Camp Funding</option>
              <option>Water Infrastructure Support</option>
              <option>Youth / Women Empowerment</option>
              <option>Strategic Collaboration</option>
              <option>Media / Press</option>
              <option>General Enquiry</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Pillar of Interest</label>
            <select class="form-select" name="pillar_of_interest">
              <option value="" disabled selected>Select pillar</option>
              <option>Health</option>
              <option>Water</option>
              <option>Education</option>
              <option>Community Empowerment</option>
              <option>All Pillars</option>
              <option>Not Sure Yet</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label class="form-label">Budget / Contribution Range</label>
          <select class="form-select" name="budget_range">
            <option value="" disabled selected>Select range (optional)</option>
            <option>Under KES 50,000</option>
            <option>KES 50,000 – 200,000</option>
            <option>KES 200,000 – 500,000</option>
            <option>KES 500,000 – 1,000,000</option>
            <option>Over KES 1,000,000</option>
            <option>USD 5,000 – 25,000</option>
            <option>USD 25,000 – 100,000</option>
            <option>Over USD 100,000</option>
            <option>Prefer not to say</option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">Message <span>*</span></label>
          <textarea class="form-textarea" name="message" placeholder="Tell us about your organisation, what drew you to the Foundation, and how you'd like to partner with us..." required></textarea>
        </div>

        <div class="form-group">
          <label class="form-checkbox">
            <input type="checkbox" name="consent" value="yes" required>
            <span class="form-checkbox-text">I consent to the Wangui Ngirici Foundation storing my details and contacting me regarding my enquiry. I understand my information will not be shared with third parties.</span>
          </label>
        </div>

        <!-- Formspree honeypot spam filter -->
        <input type="text" name="_gotcha" style="display:none">

        <button type="submit" class="form-submit">Send Enquiry →</button>

        <div class="form-success" id="formSuccess">
          <span class="success-icon">✅</span>
          <p><strong>Thank you for reaching out!</strong><br>Your enquiry has been received. A member of our partnerships team will be in touch within 48 hours.</p>
        </div>
      </form>
    </div>
  </div>
</div>
<script>
function showPage(id) {
  // Hide all pages
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  // Show target
  document.getElementById('page-' + id).classList.add('active');
  // Update nav active state
  document.querySelectorAll('.nav-links a').forEach(a => a.classList.remove('active'));
  const navEl = document.getElementById('nav-' + id);
  if (navEl) navEl.classList.add('active');
  // Scroll to top
  window.scrollTo({top: 0, behavior: 'smooth'});
}

function handleSubmit(e) {
  e.preventDefault();
  const form = document.getElementById('enquiryForm');
  const success = document.getElementById('formSuccess');
  const btn = form.querySelector('.form-submit');
  btn.textContent = 'Sending…';
  btn.style.opacity = '0.7';
  setTimeout(() => {
    form.querySelectorAll('.form-input, .form-select, .form-textarea').forEach(el => el.value = '');
    btn.textContent = 'Send Enquiry →';
    btn.style.opacity = '1';
    success.style.display = 'block';
    success.scrollIntoView({behavior: 'smooth', block: 'center'});
    setTimeout(() => { success.style.display = 'none'; }, 6000);
  }, 1200);
}
</script>
</body>
</html>
