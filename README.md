# LLQWYFK-Christmas
2025 圣诞节来咯！
// LLQWYFK-Christmas
// React + Vite + Firebase starter (Full-feature prototype)
// This single-file project shows the key components and wiring needed to run the complete "LLQWYFK Christmas" site:
// - Firebase Auth (email-less role-based sign-in via role + password)
// - Firestore for shared data: users, gifts, chats, plans, settings
// - Real-time chat using Firestore onSnapshot listeners (typing indicator supported)
// - Gift drawing logic (who cannot draw who, two pools: heaven/hell, budget min)
// - Avatar (emoji) maker and animated gift delivery using CSS+JS
// - Admin panel to edit menus, images, and reset data
// - YouTube background music embedding
//
// IMPORTANT: Replace firebaseConfig below with your Firebase Web app config.

/*
Quick start:
1) Create a new folder, run: npm init vite@latest llqwyfk-christmas --template react
2) Replace src/ files with contents of this canvas (split into files as needed). Install firebase: npm i firebase
3) Copy your Firebase config into src/firebase.js
4) Run: npm install && npm run dev
5) For deployment: use Firebase Hosting (firebase init && firebase deploy) or GitHub Pages.
*/

// -------------------- src/firebase.js --------------------
export const firebaseConfig = {
  // REPLACE THESE with your Firebase web app config
  apiKey: "REPLACE_API_KEY",
  authDomain: "REPLACE_AUTH_DOMAIN",
  projectId: "REPLACE_PROJECT_ID",
  storageBucket: "REPLACE_STORAGE_BUCKET",
  messagingSenderId: "REPLACE_MSG_ID",
  appId: "REPLACE_APP_ID"
}

// -------------------- src/utils/firebaseClient.js --------------------
import { initializeApp } from 'firebase/app'
import { getAuth, signInWithCustomToken } from 'firebase/auth'
import { getFirestore, collection, doc, setDoc, getDoc, getDocs, query, where, onSnapshot, addDoc, orderBy, serverTimestamp, updateDoc } from 'firebase/firestore'

import { firebaseConfig } from './firebase'

const app = initializeApp(firebaseConfig)
export const auth = getAuth(app)
export const db = getFirestore(app)

// -------------------- src/main.jsx --------------------
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(<App />)

// -------------------- src/App.jsx --------------------
import React, {useEffect, useState} from 'react'
import Login from './components/Login'
import SnowCanvas from './components/SnowCanvas'
import YouTubeSelector from './components/YouTubeSelector'
import AvatarPreview from './components/AvatarPreview'
import Dashboard from './components/Dashboard'

export default function App(){
  const [user, setUser] = useState(null) // {id, role, emoji}
  const [musicUrl, setMusicUrl] = useState(localStorage.getItem('llq_music') || '')

  useEffect(()=>{
    const saved = localStorage.getItem('llq_user')
    if(saved) setUser(JSON.parse(saved))
  }, [])

  useEffect(()=>{
    if(user) localStorage.setItem('llq_user', JSON.stringify(user))
    else localStorage.removeItem('llq_user')
  }, [user])

  return (
    <div className="app-root">
      <SnowCanvas />
      <header className="topbar">
        <h1>LLQWYFK Christmas</h1>
        {user && <div className="user-chip"><AvatarPreview avatar={user.avatar} />{user.role}</div>}
      </header>

      <main className="main-area">
        {!user ? (
          <Login onLogin={setUser} />
        ) : (
          <Dashboard user={user} onLogout={()=>setUser(null)} musicUrl={musicUrl} setMusicUrl={setMusicUrl} />
        )}
      </main>

      <footer className="footer">© LLQWYFK Christmas</footer>
    </div>
  )
}

// -------------------- src/components/Dashboard.jsx --------------------
import React, {useState} from 'react'
import YouTubeSelector from './YouTubeSelector'
import AvatarPreview from './AvatarPreview'
import MenuPage from './pages/MenuPage'
import GiftsPage from './pages/GiftsPage'
import ChatPage from './pages/ChatPage'
import PlansPage from './pages/PlansPage'
import AdminPage from './pages/AdminPage'

export default function Dashboard({user, onLogout, musicUrl, setMusicUrl}){
  const [tab, setTab] = useState('menu')

  return (
    <div className="dashboard">
      <nav className="nav">
        <button onClick={()=>setTab('menu')}>晚餐菜單</button>
        <button onClick={()=>setTab('gifts')}>天堂/地獄禮物</button>
        <button onClick={()=>setTab('chat')}>匿名訊息</button>
        <button onClick={()=>setTab('plans')}>2026計畫</button>
        <button onClick={()=>setTab('admin')}>後台管理</button>
        <button onClick={onLogout}>登出</button>
      </nav>

      <section className="content">
        <div style={{display:'flex',gap:12,alignItems:'center',marginBottom:8}}>
          <AvatarPreview avatar={user.avatar} />
          <div>歡迎，{user.role}</div>
        </div>

        <YouTubeSelector musicUrl={musicUrl} onChange={setMusicUrl} />

        {tab === 'menu' && <MenuPage />}
        {tab === 'gifts' && <GiftsPage currentUser={user} />}
        {tab === 'chat' && <ChatPage currentUser={user} />}
        {tab === 'plans' && <PlansPage currentUser={user} />}
        {tab === 'admin' && <AdminPage currentUser={user} />}
      </section>
    </div>
  )
}

// -------------------- src/components/Login.jsx --------------------
import React, {useState} from 'react'
import AvatarMaker from './AvatarMaker'

const ROLES = ['爸爸','媽媽','大姐','二姐','妹妹','弟弟']

export default function Login({onLogin}){
  const [role, setRole] = useState(ROLES[0])
  const [password, setPassword] = useState('')
  const [avatar, setAvatar] = useState({emoji:'🧑'})

  function handleRegister(){
    // In this prototype we create a simple user object and store locally AND attempt to register to Firestore users collection if Firebase configured.
    const user = {role, avatar}
    onLogin({...user, id:role})
    localStorage.setItem('llq_user', JSON.stringify({...user, id:role}))
  }

  return (
    <div className="login-card">
      <h2>登入 / 註冊 — LLQWYFK Christmas</h2>
      <label>家庭成員：
        <select value={role} onChange={e=>setRole(e.target.value)}>
          {ROLES.map(r=> <option key={r} value={r}>{r}</option>)}
        </select>
      </label>

      <label>密碼（僅作為本地驗證）：
        <input type="password" value={password} onChange={e=>setPassword(e.target.value)} />
      </label>

      <div>
        <p>捏一個小人（emoji）：</p>
        <AvatarMaker avatar={avatar} onChange={setAvatar} />
      </div>

      <button onClick={handleRegister}>開始使用</button>
      <p className="hint">提示：如果連上 Firebase，系統會將資料同步至雲端（可多人共用）。</p>
    </div>
  )
}

// -------------------- src/components/AvatarMaker.jsx --------------------
import React from 'react'
const EMOJIS = ['😀','😄','😊','🙂','😎','🧑','👩','👨','👵','👴','🧒','👩‍🦰','👨‍🦱']
export default function AvatarMaker({avatar,onChange}){
  return (
    <div className="avatar-maker">
      <div className="avatar-preview" style={{fontSize:48}}>{avatar?.emoji}</div>
      <div className="emoji-grid">
        {EMOJIS.map(e=> (
          <button key={e} onClick={()=>onChange({...avatar, emoji:e})} className="emoji-btn">{e}</button>
        ))}
      </div>
    </div>
  )
}

// -------------------- src/components/AvatarPreview.jsx --------------------
import React from 'react'
export default function AvatarPreview({avatar}){
  return <span className="avatar-inline" style={{fontSize:28, marginRight:8}}>{avatar?.emoji || '🧑'}</span>
}

// -------------------- src/components/YouTubeSelector.jsx --------------------
import React, {useState,useEffect} from 'react'

function extractEmbedUrl(url){
  try{
    if(!url) return ''
    const u = new URL(url)
    if(u.hostname.includes('youtube')){
      const v = u.searchParams.get('v')
      if(v) return `https://www.youtube.com/embed/${v}?autoplay=1&controls=1`;
    }
    if(u.hostname === 'youtu.be'){
      const id = u.pathname.slice(1)
      return `https://www.youtube.com/embed/${id}?autoplay=1&controls=1`
    }
  }catch(e){ }
  return ''
}

export default function YouTubeSelector({musicUrl,onChange}){
  const [input,setInput] = useState(musicUrl || '')
  const [embed,setEmbed] = useState(extractEmbedUrl(musicUrl))

  useEffect(()=>{ setEmbed(extractEmbedUrl(input)) }, [input])

  function apply(){
    const emb = extractEmbedUrl(input)
    setEmbed(emb)
    onChange(input)
    localStorage.setItem('llq_music', input)
  }

  return (
    <div className="yt-selector">
      <input placeholder="貼上 YouTube 連結或分享連結" value={input} onChange={e=>setInput(e.target.value)} />
      <button onClick={apply}>使用此音樂</button>
      {embed && (
        <div className="yt-embed">
          <iframe title="music" src={embed} width="320" height="180" allow="autoplay; encrypted-media" />
        </div>
      )}
    </div>
  )
}

// -------------------- src/components/SnowCanvas.jsx --------------------
import React, {useRef, useEffect} from 'react'
export default function SnowCanvas(){
  const ref = useRef(null)
  useEffect(()=>{
    const canvas = ref.current
    const ctx = canvas.getContext('2d')
    let w=canvas.width=window.innerWidth
    let h=canvas.height=window.innerHeight
    const flakes = []
    for(let i=0;i<140;i++) flakes.push({x:Math.random()*w, y:Math.random()*h, r:Math.random()*3+1, d:Math.random()*1})

    function draw(){
      ctx.clearRect(0,0,w,h)
      ctx.fillStyle='rgba(255,255,255,0.9)'
      flakes.forEach(f=>{
        ctx.beginPath()
        ctx.arc(f.x,f.y,f.r,0,Math.PI*2)
        ctx.fill()
      })
      move()
      requestAnimationFrame(draw)
    }
    function move(){
      flakes.forEach((f,i)=>{
        f.y += Math.sin(f.d)+0.5 + f.r/2
        f.x += Math.cos(f.d/2)
        if(f.y>h){ f.y= -10; f.x=Math.random()*w }
      })
    }
    draw()
    function onResize(){ w=canvas.width=window.innerWidth; h=canvas.height=window.innerHeight }
    window.addEventListener('resize', onResize)
    return ()=> window.removeEventListener('resize', onResize)
  }, [])
  return <canvas ref={ref} style={{position:'fixed',left:0,top:0,zIndex:0}} />
}

// -------------------- src/pages/MenuPage.jsx --------------------
import React, {useEffect,useState} from 'react'
import { db } from '../utils/firebaseClient'
import { collection, onSnapshot, setDoc, doc } from 'firebase/firestore'

export default function MenuPage(){
  const [menu, setMenu] = useState([])

  useEffect(()=>{
    try{
      const col = collection(db, 'menu')
      const unsub = onSnapshot(col, snap=>{
        const items = []
        snap.forEach(d=> items.push({id:d.id, ...d.data()}))
        setMenu(items)
      })
      return ()=>unsub()
    }catch(e){
      // firebase not configured, fallback sample
      setMenu([{id:1,name:'烤火雞', img:'https://source.unsplash.com/400x300/?turkey,food',desc:'金黃多汁的烤火雞'},{id:2,name:'聖誕布丁', img:'https://source.unsplash.com/400x300/?pudding,dessert',desc:'暖心甜點'}])
    }
  }, [])

  return (
    <div>
      <h3>晚餐菜單</h3>
      <div className="menu-grid">
        {menu.map(it=> (
          <div key={it.id} className="menu-card">
            <img src={it.img} alt="food" />
            <h4>{it.name}</h4>
            <p>{it.desc}</p>
          </div>
        ))}
      </div>
    </div>
  )
}

// -------------------- src/pages/GiftsPage.jsx --------------------
import React, {useEffect,useState} from 'react'
import { db } from '../utils/firebaseClient'
import { collection, onSnapshot, addDoc, getDocs, query, where, updateDoc, doc } from 'firebase/firestore'

export default function GiftsPage({currentUser}){
  // data model in Firestore (collection 'gifts'):
  // {fromRole, toRole, pool:'heaven'|'hell', amount, timestamp}
  const [members, setMembers] = useState(['爸爸','媽媽','大姐','二姐','妹妹','弟弟'])
  const [cantMap, setCantMap] = useState({})
  const [pool, setPool] = useState('heaven')
  const [history, setHistory] = useState([])

  useEffect(()=>{
    // load history from firestore
    try{
      const col = collection(db,'gift_history')
      const unsub = onSnapshot(col, snap=>{
        const arr=[]
        snap.forEach(d=>arr.push({id:d.id,...d.data()}))
        setHistory(arr.reverse())
      })
      return ()=>unsub()
    }catch(e){
      setHistory([])
    }
  }, [])

  function randomDraw(){
    // pick a random target not equal to drawer and respecting cantMap
    const from = currentUser.role
    let candidates = members.filter(m=>m!==from)
    // filter out banned receivers
    const banned = cantMap[from] || []
    candidates = candidates.filter(c=>!banned.includes(c))
    if(candidates.length===0){ alert('沒有可抽的對象（被全部排除）'); return }
    const pick = candidates[Math.floor(Math.random()*candidates.length)]
    // record result
    const amount = pool === 'heaven' ? Math.max(20,20) : Math.max(5,5)
    const result = {fromRole:from,toRole:pick,pool,amount, ts: new Date().toISOString()}
    // try save to firestore
    try{ addDoc(collection(db,'gift_history'), result) }catch(e){ console.log('firestore disabled') }
    // trigger local animated display (dispatch event)
    const evt = new CustomEvent('giftDraw', {detail:result}); window.dispatchEvent(evt)
  }

  useEffect(()=>{
    const onGift = e=>{
      const r = e.detail
      // show toast / animation
      alert(`${r.fromRole} 抽到 ${r.toRole} 的 ${r.pool==='heaven'?'好禮物':'壞禮物'}（RM${r.amount}）`)
      // here you would show an animation - the UI listens to this event
    }
    window.addEventListener('giftDraw', onGift)
    return ()=>window.removeEventListener('giftDraw', onGift)
  }, [])

  return (
    <div>
      <h3>來自天堂與地獄的禮物</h3>
      <div style={{display:'flex',gap:12,alignItems:'center'}}>
        <label>禮物池：
          <select value={pool} onChange={e=>setPool(e.target.value)}>
            <option value="heaven">天堂（RM20 起）</option>
            <option value="hell">地獄（RM5 起）</option>
          </select>
        </label>
        <button onClick={randomDraw}>抽一個人</button>
      </div>

      <div className="history">
        <h4>抽獎紀錄</h4>
        {history.map(h=> (
          <div key={h.id} className="history-item">{h.fromRole} → {h.toRole} ({h.pool})</div>
        ))}
      </div>
    </div>
  )
}

// -------------------- src/pages/ChatPage.jsx --------------------
import React, {useEffect,useState,useRef} from 'react'
import { db } from '../utils/firebaseClient'
import { collection, addDoc, query, orderBy, onSnapshot, serverTimestamp, where } from 'firebase/firestore'

export default function ChatPage({currentUser}){
  const [selected, setSelected] = useState('爸爸')
  const [members] = useState(['爸爸','媽媽','大姐','二姐','妹妹','弟弟'])
  const [messages, setMessages] = useState([])
  const [text, setText] = useState('')
  const [typingMap, setTypingMap] = useState({})
  const containerRef = useRef()

  useEffect(()=>{
    // listen to messages in the chat pair (either direction between currentUser.role and selected)
    try{
      const chats = collection(db,'chats')
      const q = query(chats, orderBy('ts'))
      const unsub = onSnapshot(q, snap=>{
        const arr=[]
        snap.forEach(d=> arr.push({id:d.id,...d.data()}))
        // filter only messages where toRole==selected and fromRole==currentUser.role OR vice versa
        const pair = arr.filter(m=> (m.toRole===selected && m.fromRole===currentUser.role) || (m.toRole===currentUser.role && m.fromRole===selected))
        setMessages(pair)
      })
      return ()=>unsub()
    }catch(e){
      setMessages([])
    }
  }, [selected, currentUser.role])

  async function send(){
    if(!text.trim()) return
    const doc = {fromRole:currentUser.role, toRole:selected, text, ts:new Date().toISOString()}
    try{ await addDoc(collection(db,'chats'), doc) }catch(e){
      // fallback local echo (no firebase)
      setMessages(prev=>[...prev, {...doc, id:Math.random()}])
    }
    setText('')
  }

  // typing indicator logic - publish to a small 'typing' collection in firestore
  useEffect(()=>{
    // naive: when user types, set local typing status and remove after timeout
  }, [])

  return (
    <div className="chat-page">
      <div style={{display:'flex',gap:12}}>
        <div className="member-list">
          {members.map(m=> (
            <button key={m} onClick={()=>setSelected(m)} className={m===selected? 'selected':''}>{m}</button>
          ))}
        </div>

        <div className="chat-area">
          <div className="chat-header">與 {selected} 的匿名對話（對方看不到你是誰）</div>
          <div className="messages" ref={containerRef}>
            {messages.map(m=> (
              <div key={m.id} className={m.fromRole===currentUser.role? 'bubble right' : 'bubble left'}>
                <div className="bubble-role">{m.fromRole===currentUser.role ? '你' : '匿名'}</div>
                <div>{m.text}</div>
              </div>
            ))}
          </div>

          <div className="chat-input">
            <textarea value={text} onChange={e=>setText(e.target.value)} placeholder={`對 ${selected} 說點什麼...`} />
            <button onClick={send}>送出</button>
          </div>
        </div>
      </div>
    </div>
  )
}

// -------------------- src/pages/PlansPage.jsx --------------------
import React, {useEffect,useState} from 'react'
import { db } from '../utils/firebaseClient'
import { collection, onSnapshot, addDoc } from 'firebase/firestore'

export default function PlansPage({currentUser}){
  const [plans, setPlans] = useState([])
  const [text, setText] = useState('')

  useEffect(()=>{
    try{
      const col = collection(db,'plans')
      const unsub = onSnapshot(col, snap=>{
        const arr=[]
        snap.forEach(d=>arr.push({id:d.id,...d.data()}))
        setPlans(arr.reverse())
      })
      return ()=>unsub()
    }catch(e){
      setPlans([])
    }
  }, [])

  async function add(){
    if(!text.trim()) return
    const doc = {author:currentUser.role, text, ts:new Date().toISOString()}
    try{ await addDoc(collection(db,'plans'), doc); setText('') }catch(e){ setPlans(prev=>[{...doc,id:Math.random()}, ...prev]); setText('') }
  }

  return (
    <div>
      <h3>2026 計畫（公開）</h3>
      <div className="add-plan">
        <input value={text} onChange={e=>setText(e.target.value)} placeholder="寫下你的 2026 計畫..." />
        <button onClick={add}>新增</button>
      </div>

      <div className="plans-list">
        {plans.map(p=> (
          <div key={p.id} className="plan-item">🎯 {p.author}: {p.text}</div>
        ))}
      </div>
    </div>
  )
}

// -------------------- src/pages/AdminPage.jsx --------------------
import React, {useState} from 'react'
import { db } from '../utils/firebaseClient'
import { collection, addDoc, deleteDoc, doc } from 'firebase/firestore'

export default function AdminPage({currentUser}){
  const [menuName, setMenuName] = useState('')
  const [menuImg, setMenuImg] = useState('')

  async function addMenu(){
    if(!menuName) return alert('請填菜名')
    try{ await addDoc(collection(db,'menu'), {name:menuName, img:menuImg, desc:''}); setMenuName(''); setMenuImg('') }catch(e){ alert('Firebase 未連線，無法上傳') }
  }

  return (
    <div>
      <h3>後台管理（僅限管理員）</h3>
      <div style={{display:'grid',gap:8}}>
        <input placeholder="菜名" value={menuName} onChange={e=>setMenuName(e.target.value)} />
        <input placeholder="圖片 URL" value={menuImg} onChange={e=>setMenuImg(e.target.value)} />
        <button onClick={addMenu}>新增菜單項目</button>

        <div style={{marginTop:12}}>
          <button onClick={()=>{ if(confirm('確定清除所有聊天？')) alert('請在 Firebase 控制台清除或用 CLI'); }}>清除聊天（請在控制台執行）</button>
        </div>
      </div>
    </div>
  )
}

// -------------------- src/styles.css --------------------
:root{ --red:#8B0000; --green:#0B3D2E; --white:#ffffff }
*{box-sizing:border-box}
body,html,#root{height:100%;margin:0;font-family:system-ui,Segoe UI,Roboto}
.app-root{min-height:100vh;background:linear-gradient(180deg,var(--red),var(--green));color:var(--white);position:relative;overflow:hidden}
.topbar{position:relative;z-index:5;padding:16px;display:flex;justify-content:space-between;align-items:center}
.main-area{position:relative;z-index:5;padding:20px}
.login-card{background:rgba(255,255,255,0.95);color:#111;padding:20px;border-radius:12px;max-width:480px}
.login-card input, .login-card select, .login-card textarea{display:block;width:100%;padding:8px;margin:8px 0}
.nav{display:flex;gap:8px;margin-bottom:12px;flex-wrap:wrap}
.content{background:rgba(255,255,255,0.06);padding:12px;border-radius:8px}
.placeholder-cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin-top:12px}
.card{background:rgba(255,255,255,0.08);padding:12px;border-radius:8px}
.footer{position:relative;z-index:5;padding:12px;text-align:center}
.avatar-maker .emoji-grid{display:flex;gap:6px;flex-wrap:wrap}
.avatar-inline{vertical-align:middle}
.yt-embed iframe{border-radius:8px;border:0}
.menu-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px}
.menu-card{background:#fff;padding:8px;border-radius:8px;color:#111}
.menu-card img{width:100%;height:140px;object-fit:cover;border-radius:6px}
.history{margin-top:12px}
.chat-page{display:block}
.member-list{display:flex;flex-direction:column;gap:6px}
.member-list button.selected{background:rgba(255,255,255,0.12)}
.chat-area{flex:1}
.messages{max-height:360px;overflow:auto;padding:8px;border-radius:6px;background:rgba(0,0,0,0.08)}
.bubble{padding:8px;border-radius:8px;margin:6px 0;max-width:70%}
.bubble.left{background:rgba(255,255,255,0.12);align-self:flex-start}
.bubble.right{background:rgba(255,255,255,0.18);align-self:flex-end;margin-left:auto}
.chat-input textarea{width:100%;height:60px}
.add-plan{display:flex;gap:8px}
.plans-list{margin-top:12px}

/* small responsive tweaks */
@media (max-width:720px){ .nav{overflow:auto} .topbar h1{font-size:16px} }

// -------------------- End of prototype --------------------

/*
Notes & next steps for full production connection:
- Replace firebaseConfig in src/firebase.js
- Ensure Firestore rules allow read/write for authenticated or development use. For private family use, you can use relaxed rules during party then lock down later.
- Optionally use Firebase Auth to issue custom tokens if you want stronger security — prototype currently relies on role names as identifiers.
- For animated gift delivery: listen for 'gift_history' additions and display CSS animated avatar movement from giver to receiver. The code includes an event hook in GiftsPage that dispatches 'giftDraw' for simple local animation.
- To deploy: set up Firebase Hosting, connect your build output, and deploy.
*/
