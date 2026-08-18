<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StudyHub | Online Learning</title>

<style>
:root{
  --primary:#2563eb;
  --primary2:#4f46e5;
  --bg:#f5f7fb;
  --card:#ffffff;
  --text:#172033;
  --muted:#718096;
  --border:#e5e7eb;
  --sidebar:#111827;
  --success:#16a34a;
  --danger:#dc2626;
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
}

body{
  font-family:Arial,Helvetica,sans-serif;
  background:var(--bg);
  color:var(--text);
  overflow-x:hidden;
}

button{
  font-family:inherit;
}

.app{
  display:flex;
  min-height:100vh;
}

/* SIDEBAR */

.sidebar{
  width:250px;
  background:var(--sidebar);
  color:white;
  position:fixed;
  left:0;
  top:0;
  bottom:0;
  padding:25px 16px;
  z-index:1000;
  transition:.3s;
}

.logo{
  font-size:25px;
  font-weight:800;
  padding:0 14px 30px;
}

.logo span{
  color:#60a5fa;
}

.menu-title{
  color:#94a3b8;
  font-size:12px;
  text-transform:uppercase;
  letter-spacing:1px;
  margin:15px 14px 10px;
}

.nav-btn{
  width:100%;
  border:0;
  background:transparent;
  color:#cbd5e1;
  text-align:left;
  padding:13px 15px;
  border-radius:10px;
  margin:3px 0;
  cursor:pointer;
  font-size:15px;
  transition:.2s;
}

.nav-btn:hover,
.nav-btn.active{
  background:#1d4ed8;
  color:white;
}

.sidebar-bottom{
  position:absolute;
  left:16px;
  right:16px;
  bottom:20px;
}

.logout{
  color:#fca5a5;
}

/* MAIN */

.main{
  margin-left:250px;
  width:calc(100% - 250px);
}

/* TOPBAR */

.topbar{
  height:75px;
  background:white;
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 35px;
  position:sticky;
  top:0;
  z-index:500;
}

.menu-mobile{
  display:none;
  border:0;
  background:none;
  font-size:25px;
  cursor:pointer;
}

.search{
  width:350px;
  background:#f3f4f6;
  border-radius:12px;
  padding:12px 16px;
  display:flex;
  gap:10px;
  align-items:center;
}

.search input{
  width:100%;
  border:0;
  outline:none;
  background:transparent;
  font-size:14px;
}

.top-actions{
  display:flex;
  align-items:center;
  gap:15px;
}

.icon-btn{
  width:42px;
  height:42px;
  border:1px solid var(--border);
  background:white;
  border-radius:10px;
  cursor:pointer;
  font-size:18px;
}

.profile{
  display:flex;
  align-items:center;
  gap:10px;
}

.avatar{
  width:40px;
  height:40px;
  border-radius:50%;
  background:linear-gradient(135deg,#2563eb,#7c3aed);
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  font-weight:bold;
}

/* CONTENT */

.content{
  padding:32px;
}

.page{
  display:none;
}

.page.active{
  display:block;
}

.welcome{
  background:linear-gradient(135deg,#2563eb,#4f46e5);
  color:white;
  border-radius:22px;
  padding:35px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  min-height:230px;
  overflow:hidden;
}

.welcome h1{
  font-size:34px;
  margin-bottom:12px;
}

.welcome p{
  color:#dbeafe;
  line-height:1.6;
  max-width:650px;
}

.welcome-emoji{
  font-size:120px;
  opacity:.9;
}

.primary{
  border:0;
  background:white;
  color:#2563eb;
  padding:12px 20px;
  border-radius:10px;
  font-weight:bold;
  cursor:pointer;
  margin-top:22px;
}

.primary:hover{
  transform:translateY(-2px);
}

/* STATS */

.stats{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:18px;
  margin:25px 0;
}

.stat{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:16px;
  padding:22px;
}

.stat-top{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

.stat-icon{
  width:45px;
  height:45px;
  border-radius:12px;
  background:#eff6ff;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:21px;
}

.stat h2{
  margin-top:15px;
  font-size:28px;
}

.stat p{
  color:var(--muted);
  margin-top:5px;
  font-size:14px;
}

/* SECTION HEADER */

.section-header{
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin:30px 0 18px;
}

.section-header h2{
  font-size:22px;
}

.section-header button{
  border:0;
  background:none;
  color:var(--primary);
  font-weight:bold;
  cursor:pointer;
}

/* COURSE GRID */

.course-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
}

.course{
  background:white;
  border:1px solid var(--border);
  border-radius:17px;
  padding:22px;
  transition:.25s;
}

.course:hover{
  transform:translateY(-5px);
  box-shadow:0 15px 35px rgba(0,0,0,.08);
}

.course-icon{
  width:58px;
  height:58px;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:28px;
  border-radius:15px;
  background:#eff6ff;
  margin-bottom:17px;
}

.course h3{
  font-size:18px;
  margin-bottom:8px;
}

.course p{
  color:var(--muted);
  line-height:1.5;
  font-size:14px;
  min-height:42px;
}

.course-info{
  display:flex;
  justify-content:space-between;
  color:#64748b;
  font-size:13px;
  margin:17px 0 8px;
}

.progress{
  height:7px;
  background:#e5e7eb;
  border-radius:10px;
  overflow:hidden;
}

.progress div{
  height:100%;
  background:linear-gradient(90deg,#2563eb,#6366f1);
}

.course-btn{
  width:100%;
  margin-top:17px;
  border:0;
  background:#eff6ff;
  color:#2563eb;
  padding:11px;
  border-radius:9px;
  cursor:pointer;
  font-weight:bold;
}

/* ACTIVITY */

.activity{
  background:white;
  border:1px solid var(--border);
  border-radius:17px;
  padding:22px;
}

.activity-item{
  display:flex;
  align-items:center;
  gap:14px;
  padding:15px 0;
  border-bottom:1px solid var(--border);
}

.activity-item:last-child{
  border-bottom:0;
}

.activity-icon{
  width:40px;
  height:40px;
  background:#eff6ff;
  border-radius:10px;
  display:flex;
  align-items:center;
  justify-content:center;
}

.activity small{
  color:var(--muted);
}

/* COURSES PAGE */

.page-title{
  margin-bottom:25px;
}

.page-title h1{
  font-size:30px;
}

.page-title p{
  color:var(--muted);
  margin-top:7px;
}

.filter-bar{
  display:flex;
  gap:10px;
  margin-bottom:22px;
}

.filter{
  border:1px solid var(--border);
  background:white;
  padding:10px 17px;
  border-radius:9px;
  cursor:pointer;
}

.filter.active{
  background:#2563eb;
  color:white;
}

/* LESSON */

.lesson-layout{
  display:grid;
  grid-template-columns:1fr 300px;
  gap:20px;
}

.video-card,
.notes-card,
.lesson-list{
  background:white;
  border:1px solid var(--border);
  border-radius:17px;
  padding:22px;
}

.video{
  height:400px;
  background:#0f172a;
  border-radius:14px;
  color:white;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
}

.play{
  width:75px;
  height:75px;
  border-radius:50%;
  border:0;
  background:#2563eb;
  color:white;
  font-size:30px;
  cursor:pointer;
}

.video h2{
  margin-top:20px;
}

.video p{
  color:#94a3b8;
  margin-top:7px;
}

.lesson-title{
  margin:20px 0 10px;
}

.notes-card p{
  color:#64748b;
  line-height:1.7;
}

.back-btn{
  border:0;
  background:#eff6ff;
  color:#2563eb;
  padding:10px 16px;
  border-radius:9px;
  cursor:pointer;
  font-weight:bold;
  margin-bottom:18px;
}

.complete{
  border:0;
  background:#16a34a;
  color:white;
  padding:12px 17px;
  border-radius:9px;
  cursor:pointer;
  font-weight:bold;
  margin-top:18px;
}

/* LESSON LIST */

.lesson-list h3{
  margin-bottom:15px;
}

.lesson-item{
  padding:14px;
  border-radius:10px;
  margin-bottom:8px;
  background:#f8fafc;
  cursor:pointer;
}

.lesson-item:hover{
  background:#eff6ff;
}

.lesson-item.active{
  background:#dbeafe;
  color:#1d4ed8;
}

/* QUIZ */

.quiz-card{
  max-width:800px;
  background:white;
  border:1px solid var(--border);
  border-radius:18px;
  padding:30px;
}

.quiz-question{
  font-size:21px;
  margin:20px 0;
}

.option{
  display:block;
  width:100%;
  padding:15px;
  margin:10px 0;
  border:2px solid var(--border);
  background:white;
  border-radius:10px;
  text-align:left;
  cursor:pointer;
}

.option:hover{
  border-color:#2563eb;
}

.option.correct{
  background:#dcfce7;
  border-color:#16a34a;
}

.option.wrong{
  background:#fee2e2;
  border-color:#dc2626;
}

/* PROFILE */

.profile-card{
  max-width:650px;
  background:white;
  border:1px solid var(--border);
  border-radius:18px;
  padding:30px;
}

.big-avatar{
  width:90px;
  height:90px;
  border-radius:50%;
  background:linear-gradient(135deg,#2563eb,#7c3aed);
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:32px;
  font-weight:bold;
  margin-bottom:20px;
}

.field{
  margin-top:18px;
}

.field label{
  display:block;
  font-size:13px;
  color:var(--muted);
  margin-bottom:7px;
}

.field input{
  width:100%;
  padding:13px;
  border:1px solid var(--border);
  border-radius:9px;
  outline:none;
}

/* TOAST */

.toast{
  position:fixed;
  right:25px;
  bottom:25px;
  background:#111827;
  color:white;
  padding:15px 20px;
  border-radius:10px;
  transform:translateY(100px);
  opacity:0;
  transition:.3s;
  z-index:3000;
}

.toast.show{
  transform:translateY(0);
  opacity:1;
}

/* DARK */

body.dark{
  --bg:#0f172a;
  --card:#1e293b;
  --text:#f8fafc;
  --muted:#94a3b8;
  --border:#334155;
}

body.dark .topbar,
body.dark .course,
body.dark .stat,
body.dark .activity,
body.dark .video-card,
body.dark .notes-card,
body.dark .lesson-list,
body.dark .quiz-card,
body.dark .profile-card{
  background:#1e293b;
}

body.dark .search,
body.dark .filter,
body.dark .icon-btn,
body.dark .option,
body.dark .field input{
  background:#0f172a;
  color:white;
}

/* MOBILE */

@media(max-width:1100px){

  .course-grid{
    grid-template-columns:repeat(2,1fr);
  }

  .stats{
    grid-template-columns:repeat(2,1fr);
  }
}

@media(max-width:800px){

  .sidebar{
    transform:translateX(-100%);
  }

  .sidebar.open{
    transform:translateX(0);
  }

  .main{
    margin-left:0;
    width:100%;
  }

  .menu-mobile{
    display:block;
  }

  .search{
    width:220px;
  }

  .welcome-emoji{
    display:none;
  }

  .lesson-layout{
    grid-template-columns:1fr;
  }
}

@media(max-width:600px){

  .topbar{
    padding:0 15px;
  }

  .search{
    display:none;
  }

  .profile span{
    display:none;
  }

  .content{
    padding:18px;
  }

  .welcome{
    padding:25px;
  }

  .welcome h1{
    font-size:27px;
  }

  .stats,
  .course-grid{
    grid-template-columns:1fr;
  }

  .video{
    height:260px;
  }
}
</style>
</head>

<body>

<div class="app">

<!-- SIDEBAR -->

<aside class="sidebar" id="sidebar">

  <div class="logo">
    📚 Study<span>Hub</span>
  </div>

  <div class="menu-title">MAIN MENU</div>

  <button class="nav-btn active" onclick="showPage('dashboard',this)">
    🏠 Dashboard
  </button>

  <button class="nav-btn" onclick="showPage('courses',this)">
    📚 My Courses
  </button>

  <button class="nav-btn" onclick="showPage('lesson',this)">
    🎥 Video Lessons
  </button>

  <button class="nav-btn" onclick="showPage('quiz',this)">
    📝 Quizzes
  </button>

  <button class="nav-btn" onclick="showPage('progress',this)">
    📊 My Progress
  </button>

  <div class="menu-title">ACCOUNT</div>

  <button class="nav-btn" onclick="showPage('profile',this)">
    👤 Profile
  </button>

  <button class="nav-btn" onclick="toggleDark()">
    🌙 Dark Mode
  </button>

  <div class="sidebar-bottom">
    <button class="nav-btn logout" onclick="logout()">
      🚪 Logout
    </button>
  </div>

</aside>


<!-- MAIN -->

<div class="main">

<!-- TOPBAR -->

<header class="topbar">

  <button class="menu-mobile" onclick="toggleSidebar()">☰</button>

  <div class="search">
    🔍
    <input
      type="text"
      id="searchInput"
      placeholder="Search courses..."
      oninput="searchCourses()"
    >
  </div>

  <div class="top-actions">

    <button class="icon-btn" onclick="showToast('🔔 No new notifications')">
      🔔
    </button>

    <div class="profile">
      <div class="avatar">U</div>
      <span>Uzair</span>
    </div>

  </div>

</header>


<!-- CONTENT -->

<div class="content">


<!-- DASHBOARD -->

<section class="page active" id="dashboard">

  <div class="welcome">

    <div>
      <h1>Welcome back, Uzair! 👋</h1>

      <p>
        Keep learning and complete your goals today.
        You are doing a great job. Keep going!
      </p>

      <button class="primary" onclick="showPageById('courses')">
        🚀 Continue Learning
      </button>
    </div>

    <div class="welcome-emoji">
      🎓
    </div>

  </div>


  <div class="stats">

    <div class="stat">
      <div class="stat-top">
        <div class="stat-icon">📚</div>
        <span>+2</span>
      </div>
      <h2>6</h2>
      <p>Total Courses</p>
    </div>

    <div class="stat">
      <div class="stat-top">
        <div class="stat-icon">🎥</div>
        <span>+5</span>
      </div>
      <h2>24</h2>
      <p>Lessons Completed</p>
    </div>

    <div class="stat">
      <div class="stat-top">
        <div class="stat-icon">🏆</div>
        <span>+3</span>
      </div>
      <h2>18</h2>
      <p>Quizzes Passed</p>
    </div>

    <div class="stat">
      <div class="stat-top">
        <div class="stat-icon">🔥</div>
        <span>Best</span>
      </div>
      <h2>7</h2>
      <p>Day Streak</p>
    </div>

  </div>


  <div class="section-header">
    <h2>Continue Learning</h2>
    <button onclick="showPageById('courses')">
      View All →
    </button>
  </div>


  <div class="course-grid">

    <div class="course">
      <div class="course-icon">💻</div>
      <h3>Computer Science</h3>
      <p>Learn programming and web development.</p>

      <div class="course-info">
        <span>12 Lessons</span>
        <b>75%</b>
      </div>

      <div class="progress">
        <div style="width:75%"></div>
      </div>

      <button class="course-btn" onclick="openLesson()">
        Continue Learning →
      </button>
    </div>


    <div class="course">
      <div class="course-icon">🔢</div>
      <h3>Mathematics</h3>
      <p>Improve your mathematics skills.</p>

      <div class="course-info">
        <span>15 Lessons</span>
        <b>65%</b>
      </div>

      <div class="progress">
        <div style="width:65%"></div>
      </div>

      <button class="course-btn" onclick="openLesson()">
        Continue Learning →
      </button>
    </div>


    <div class="course">
      <div class="course-icon">🔤</div>
      <h3>English</h3>
      <p>Grammar, vocabulary and speaking.</p>

      <div class="course-info">
        <span>10 Lessons</span>
        <b>40%</b>
      </div>

      <div class="progress">
        <div style="width:40%"></div>
      </div>

      <button class="course-btn" onclick="openLesson()">
        Continue Learning →
      </button>
    </div>

  </div>


  <div class="section-header">
    <h2>Recent Activity</h2>
  </div>

  <div class="activity">

    <div class="activity-item">
      <div class="activity-icon">🎥</div>
      <div>
        <b>Completed HTML Basics</b>
        <br>
        <small>Today • Computer Science</small>
      </div>
    </div>

    <div class="activity-item">
      <div class="activity-icon">🏆</div>
      <div>
        <b>Passed Mathematics Quiz</b>
        <br>
        <small>Yesterday • Score 90%</small>
      </div>
    </div>

    <div class="activity-item">
      <div class="activity-icon">📚</div>
      <div>
        <b>Started English Course</b>
        <br>
        <small>2 days ago</small>
      </div>
    </div>

  </div>

</section>


<!-- COURSES -->

<section class="page" id="courses">

  <div class="page-title">
    <h1>📚 My Courses</h1>
    <p>Choose a subject and start learning.</p>
  </div>

  <div class="filter-bar">
    <button class="filter active" onclick="filterCourses('all',this)">
      All
    </button>

    <button class="filter" onclick="filterCourses('science',this)">
      Science
    </button>

    <button class="filter" onclick="filterCourses('language',this)">
      Language
    </button>

    <button class="filter" onclick="filterCourses('computer',this)">
      Computer
    </button>
  </div>


  <div class="course-grid" id="allCourses">

    <div class="course" data-category="science">
      <div class="course-icon">🔢</div>
      <h3>Mathematics</h3>
      <p>Numbers, algebra, geometry and equations.</p>
      <div class="course-info">
        <span>15 Lessons</span><b>65%</b>
      </div>
      <div class="progress"><div style="width:65%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>


    <div class="course" data-category="language">
      <div class="course-icon">🔤</div>
      <h3>English</h3>
      <p>Grammar, writing, vocabulary and speaking.</p>
      <div class="course-info">
        <span>10 Lessons</span><b>40%</b>
      </div>
      <div class="progress"><div style="width:40%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>


    <div class="course" data-category="computer">
      <div class="course-icon">💻</div>
      <h3>Computer Science</h3>
      <p>Programming, HTML, CSS and JavaScript.</p>
      <div class="course-info">
        <span>20 Lessons</span><b>75%</b>
      </div>
      <div class="progress"><div style="width:75%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>


    <div class="course" data-category="science">
      <div class="course-icon">⚛️</div>
      <h3>Physics</h3>
      <p>Force, motion, energy and matter.</p>
      <div class="course-info">
        <span>14 Lessons</span><b>25%</b>
      </div>
      <div class="progress"><div style="width:25%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>


    <div class="course" data-category="science">
      <div class="course-icon">🧪</div>
      <h3>Chemistry</h3>
      <p>Atoms, elements and chemical reactions.</p>
      <div class="course-info">
        <span>12 Lessons</span><b>35%</b>
      </div>
      <div class="progress"><div style="width:35%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>


    <div class="course" data-category="science">
      <div class="course-icon">🧬</div>
      <h3>Biology</h3>
      <p>Cells, plants, animals and human body.</p>
      <div class="course-info">
        <span>13 Lessons</span><b>50%</b>
      </div>
      <div class="progress"><div style="width:50%"></div></div>
      <button class="course-btn" onclick="openLesson()">Start Course →</button>
    </div>

  </div>

</section>


<!-- LESSON -->

<section class="page" id="lesson">

  <button class="back-btn" onclick="showPageById('courses')">
    ← واپس
  </button>

  <div class="page-title">
    <h1>🎥 HTML Basics</h1>
    <p>Computer Science • Lesson 1</p>
  </div>

  <div class="lesson-layout">

    <div>

      <div class="video-card">

        <div class="video">

          <button class="play" onclick="playVideo()">
            ▶
          </button>

          <h2 id="videoStatus">
            HTML Basics
          </h2>

          <p id="videoTime">
            Click play to start lesson
          </p>

        </div>

        <h2 class="lesson-title">
          Introduction to HTML
        </h2>

        <p style="color:#64748b">
          Learn the basic structure of an HTML webpage.
        </p>

        <button class="complete" onclick="completeLesson()">
          ✓ Mark as Completed
        </button>

      </div>


      <div class="notes-card" style="margin-top:20px">

        <h2>📚 Lesson Notes</h2>

        <br>

        <p>
          HTML stands for HyperText Markup Language.
          It is used to create the structure of webpages.
        </p>

        <br>

        <p>
          Common HTML elements include headings,
          paragraphs, images, links, buttons and forms.
        </p>

      </div>

    </div>


    <div class="lesson-list">

      <h3>Course Lessons</h3>

      <div class="lesson-item active">
        ✓ Introduction to HTML
      </div>

      <div class="lesson-item">
        🔒 HTML Headings
      </div>

      <div class="lesson-item">
        🔒 HTML Paragraphs
      </div>

      <div class="lesson-item">
        🔒 HTML Links
      </div>

      <div class="lesson-item">
        🔒 HTML Images
      </div>

      <div class="lesson-item">
        🔒 HTML Forms
      </div>

    </div>

  </div>

</section>


<!-- QUIZ -->

<section class="page" id="quiz">

  <div class="page-title">
    <h1>📝 Quiz</h1>
    <p>Test your knowledge.</p>
  </div>

  <div class="quiz-card">

    <small>Question 1 of 5</small>

    <div class="quiz-question">
      What does HTML stand for?
    </div>

    <button class="option" onclick="quizAnswer(this,false)">
      A. HighText Machine Language
    </button>

    <button class="option" onclick="quizAnswer(this,true)">
      B. HyperText Markup Language
    </button>

    <button class="option" onclick="quizAnswer(this,false)">
      C. Hyper Transfer Markup Language
    </button>

    <button class="option" onclick="quizAnswer(this,false)">
      D. Home Tool Markup Language
    </button>

    <button class="complete" onclick="nextQuestion()">
      Next Question →
    </button>

    <h3 id="quizResult" style="margin-top:20px"></h3>

  </div>

</section>


<!-- PROGRESS -->

<section class="page" id="progress">

  <div class="page-title">
    <h1>📊 My Progress</h1>
    <p>Track your learning journey.</p>
  </div>

  <div class="stats">

    <div class="stat">
      <div class="stat-icon">🎯</div>
      <h2>58%</h2>
      <p>Overall Progress</p>
    </div>

    <div class="stat">
      <div class="stat-icon">⏱️</div>
      <h2>18h</h2>
      <p>Learning Time</p>
    </div>

    <div class="stat">
      <div class="stat-icon">🏆</div>
      <h2>18</h2>
      <p>Quizzes Passed</p>
    </div>

    <div class="stat">
      <div class="stat-icon">🔥</div>
      <h2>7 Days</h2>
      <p>Current Streak</p>
    </div>

  </div>


  <div class="activity">

    <h2>Course Progress</h2>

    <br>

    <p>Computer Science — 75%</p>
    <div class="progress" style="margin:10px 0 20px">
      <div style="width:75%"></div>
    </div>

    <p>Mathematics — 65%</p>
    <div class="progress" style="margin:10px 0 20px">
      <div style="width:65%"></div>
    </div>

    <p>Biology — 50%</p>
    <div class="progress" style="margin:10px 0 20px">
      <div style="width:50%"></div>
    </div>

    <p>English — 40%</p>
    <div class="progress" style="margin:10px 0 20px">
      <div style="width:40%"></div>
    </div>

  </div>

</section>


<!-- PROFILE -->

<section class="page" id="profile">

  <div class="page-title">
    <h1>👤 My Profile</h1>
    <p>Manage your student profile.</p>
  </div>

  <div class="profile-card">

    <div class="big-avatar">U</div>

    <h2>Uzair</h2>

    <p style="color:#64748b;margin-top:5px">
      Student • StudyHub
    </p>

    <div class="field">
      <label>Full Name</label>
      <input value="Uzair">
    </div>

    <div class="field">
      <label>Email</label>
      <input value="student@studyhub.com">
    </div>

    <div class="field">
      <label>Class</label>
      <input value="6th Class">
    </div>

    <button class="complete" onclick="showToast('✅ Profile saved successfully!')">
      Save Changes
    </button>

  </div>

</section>


</div>
</div>
</div>


<!-- TOAST -->

<div class="toast" id="toast"></div>


<script>

/* PAGE SYSTEM */

function showPage(pageId,button){

  document.querySelectorAll(".page").forEach(page=>{
    page.classList.remove("active");
  });

  document.getElementById(pageId).classList.add("active");

  document.querySelectorAll(".nav-btn").forEach(btn=>{
    btn.classList.remove("active");
  });

  if(button){
    button.classList.add("active");
  }

  document.getElementById("sidebar").classList.remove("open");

  window.scrollTo({
    top:0,
    behavior:"smooth"
  });
}


function showPageById(pageId){

  const button = [...document.querySelectorAll(".nav-btn")]
    .find(btn => btn.getAttribute("onclick")?.includes(pageId));

  showPage(pageId,button);
}


/* MOBILE SIDEBAR */

function toggleSidebar(){

  document.getElementById("sidebar")
    .classList.toggle("open");
}


/* DARK MODE */

function toggleDark(){

  document.body.classList.toggle("dark");

  localStorage.setItem(
    "darkMode",
    document.body.classList.contains("dark")
  );

  showToast(
    document.body.classList.contains("dark")
    ? "🌙 Dark Mode ON"
    : "☀️ Light Mode ON"
  );
}

if(localStorage.getItem("darkMode")==="true"){
  document.body.classList.add("dark");
}


/* COURSE */

function openLesson(){

  showPageById("lesson");

  showToast("🎥 Lesson opened");
}


/* VIDEO */

let playing=false;

function playVideo(){

  playing=!playing;

  if(playing){

    document.getElementById("videoStatus")
      .innerText="▶ Video Playing";

    document.getElementById("videoTime")
      .innerText="Lesson is currently playing...";

    showToast("▶ Video started");

  }else{

    document.getElementById("videoStatus")
      .innerText="⏸ Video Paused";

    document.getElementById("videoTime")
      .innerText="Video paused";
  }
}


/* COMPLETE */

function completeLesson(){

  localStorage.setItem(
    "htmlLesson",
    "completed"
  );

  showToast("🎉 Lesson completed!");

  document.getElementById("videoStatus")
    .innerText="✓ Lesson Completed";
}


/* QUIZ */

function quizAnswer(button,correct){

  const options=document.querySelectorAll(".option");

  options.forEach(option=>{
    option.disabled=true;
  });

  if(correct){

    button.classList.add("correct");

    document.getElementById("quizResult")
      .innerText="🎉 Correct Answer!";

    document.getElementById("quizResult")
      .style.color="#16a34a";

  }else{

    button.classList.add("wrong");

    document.getElementById("quizResult")
      .innerText="❌ Wrong Answer";

    document.getElementById("quizResult")
      .style.color="#dc2626";
  }
}


function nextQuestion(){

  showToast("➡ Next question loaded");

  document.getElementById("quizResult")
    .innerText="";

  document.querySelectorAll(".option")
    .forEach(option=>{
      option.disabled=false;
      option.classList.remove("correct","wrong");
    });
}


/* SEARCH */

function searchCourses(){

  const search =
    document.getElementById("searchInput")
      .value.toLowerCase();

  if(!search){
    return;
  }

  showPageById("courses");

  document.querySelectorAll("#allCourses .course")
    .forEach(course=>{

      const text=course.innerText.toLowerCase();

      course.style.display =
        text.includes(search)
        ? "block"
        : "none";
    });
}


/* FILTER */

function filterCourses(category,button){

  document.querySelectorAll(".filter")
    .forEach(btn=>{
      btn.classList.remove("active");
    });

  button.classList.add("active");

  document.querySelectorAll("#allCourses .course")
    .forEach(course=>{

      if(category==="all"){
        course.style.display="block";
      }else{
        course.style.display =
          course.dataset.category===category
          ? "block"
          : "none";
      }
    });
}


/* LOGOUT */

function logout(){

  showToast("👋 You have been logged out.");

  setTimeout(()=>{
    showPageById("dashboard");
  },1000);
}


/* TOAST */

function showToast(message){

  const toast=document.getElementById("toast");

  toast.innerText=message;

  toast.classList.add("show");

  setTimeout(()=>{
    toast.classList.remove("show");
  },2500);
}

</script>

</body>
</html>
