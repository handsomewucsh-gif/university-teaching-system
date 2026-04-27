# university-teaching-system
git add .
git commit -m "Initial commit: University Teaching Management System"
git push -u origin main
university-teaching-system/
├── README.md                           # 项目主文档
├── .gitignore                          # Git忽略文件
│
├── backend/                            # 后端 SpringBoot
│   ├── pom.xml                         # Maven配置
│   ├── README.md                       # 后端说明
│   └── src/main/
│       ├── java/com/example/
│       │   ├── TeachingSystemApplication.java
│       │   ├── controller/
│       │   │   ├── AuthController.java
│       │   │   ├── StudentController.java
│       │   │   └── ScoreController.java
│       │   └── entity/
│       │       ├── User.java
│       │       ├── Student.java
│       │       ├── Course.java
│       │       └── Score.java
│       └── resources/
│           └── application.yml
│
├── frontend/                           # 前端 Vue3
│   ├── package.json                    # NPM配置
│   ├── vite.config.js                  # Vite配置
│   ├── index.html                      # HTML入口
│   ├── README.md                       # 前端说明
│   └── src/
│       ├── main.js
│       ├── App.vue
│       ├── router/
│       │   └── index.js
│       └── views/
│           ├── Home.vue
│           ├── Student.vue
│           └── Score.vue
│
├── database/                           # 数据库脚本
│   └── schema.sql                      # MySQL初始化脚本
│
└── docs/                               # 文档
    └── SETUP.md                        # 完整安装指南
