<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GHL Expert - GoHighLevel Specialist</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
</head>
<body>

<div class="website-container">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');
    
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    .website-container {
      width: 100%;
      min-height: 100vh;
      /* Updated background to match n8n.io's deep purple gradient theme */
      background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 25%, #16213e 50%, #0f0f23 100%);
      color: white;
      /* Updated font family to Inter for modern look like n8n.io */
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
      cursor: none;
    }
    
    /* Custom gradient cursor */
    .custom-cursor {
      position: fixed;
      width: 20px;
      height: 20px;
      /* Updated cursor gradient to match n8n.io's purple and orange theme */
      background: linear-gradient(-45deg, #6366f1, #f97316, #8b5cf6, #f97316);
      background-size: 300% 100%;
      border-radius: 50%;
      pointer-events: none;
      z-index: 9999;
      transition: transform 0.1s ease;
      animation: flow 3s ease-in-out infinite;
      display: none;
    }
    
    @media (min-width: 769px) {
      .custom-cursor {
        display: block;
      }
    }

    /* Header Styles */
    .header {
      position: fixed;
      top: 0;
      width: 100%;
      /* Updated header background with subtle purple tint */
      background: rgba(15, 15, 35, 0.95);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid rgba(99, 102, 241, 0.1);
      z-index: 1000;
      padding: 15px 0;
      transition: all 0.3s ease;
    }
    
    .nav-container {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0 20px;
    }
    
    .logo {
      font-size: 1.8rem;
      font-weight: 700;
      /* Updated logo color to match n8n.io's orange accent */
      color: #f97316;
      text-shadow: 0 0 20px rgba(249, 115, 22, 0.3);
    }
    
    .nav-menu {
      display: flex;
      list-style: none;
      gap: 30px;
    }
    
    .nav-menu a {
      color: rgba(255, 255, 255, 0.9);
      text-decoration: none;
      font-weight: 500;
      transition: all 0.3s ease;
      position: relative;
    }
    
    .nav-menu a::after {
      content: '';
      position: absolute;
      bottom: -5px;
      left: 0;
      width: 0;
      height: 2px;
      background: linear-gradient(90deg, #f97316, #fb923c);
      transition: width 0.3s ease;
    }
    
    .nav-menu a:hover {
      color: #f97316;
      transform: translateY(-2px);
    }
    
    .nav-menu a:hover::after {
      width: 100%;
    }
    
    .mobile-menu-btn {
      display: none;
      background: none;
      border: none;
      color: white;
      font-size: 1.5rem;
      cursor: pointer;
      flex-direction: column;
      gap: 4px;
      padding: 8px;
      border-radius: 8px;
      /* Updated mobile menu button styling to match n8n.io theme */
      background: rgba(99, 102, 241, 0.1);
      border: 1px solid rgba(99, 102, 241, 0.3);
      backdrop-filter: blur(10px);
    }
    
    .hamburger-line {
      width: 25px;
      height: 3px;
      background: #ffffff;
      transition: all 0.3s ease;
      border-radius: 2px;
    }
    
    .mobile-menu-btn:hover {
      background: rgba(99, 102, 241, 0.2);
      border-color: rgba(99, 102, 241, 0.5);
      transform: translateY(-2px);
    }
    
    .mobile-menu-btn:hover .hamburger-line {
      background: #f97316;
    }
    
    .mobile-menu-btn.active .hamburger-line:nth-child(1) {
      transform: rotate(45deg) translate(6px, 6px);
      background: #f97316;
    }
    
    .mobile-menu-btn.active .hamburger-line:nth-child(2) {
      opacity: 0;
    }
    
    .mobile-menu-btn.active .hamburger-line:nth-child(3) {
      transform: rotate(-45deg) translate(6px, -6px);
      background: #f97316;
    }

    /* Section Styles */
    .section {
      padding: 80px 20px;
      max-width: 1200px;
      margin: 0 auto;
      position: relative;
      overflow: hidden;
    }
    
    .section .particles {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      z-index: 1;
      pointer-events: none;
    }
    
    .section > * {
      position: relative;
      z-index: 2;
    }

    /* Updated section titles styling to match n8n.io's clean typography */
    .section-title {
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 700;
      text-align: center;
      margin-bottom: 15px;
      background: linear-gradient(135deg, #ffffff 0%, #e2e8f0 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      letter-spacing: -0.02em;
    }

    .section-subtitle {
      font-size: clamp(1rem, 2vw, 1.2rem);
      color: rgba(255, 255, 255, 0.7);
      text-align: center;
      margin-bottom: 50px;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
      line-height: 1.6;
    }

    /* Hero Section */
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      /* Updated hero background to match n8n.io's sophisticated gradient */
      background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 25%, #16213e 50%, #0f0f23 100%);
      text-align: center;
      padding: 100px 20px 50px;
      position: relative;
      overflow: hidden;
    }
    
    /* Added subtle animated background elements like n8n.io */
    .hero::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: radial-gradient(circle at 20% 80%, rgba(99, 102, 241, 0.1) 0%, transparent 50%),
                  radial-gradient(circle at 80% 20%, rgba(249, 115, 22, 0.1) 0%, transparent 50%);
      animation: float 20s ease-in-out infinite;
    }
    
    .particles {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      z-index: 1;
      pointer-events: none;
    }
    
    .particle {
      position: absolute;
      /* Updated particle colors to match n8n.io's purple theme */
      background: linear-gradient(45deg, #6366f1, #8b5cf6);
      border-radius: 50%;
      opacity: 0.1;
      animation: float 6s ease-in-out infinite;
      display: none;
    }
    
    @media (min-width: 769px) {
      .particle {
        display: block;
      }
    }
    
    @keyframes float {
      0%, 100% {
        transform: translateY(0px) rotate(0deg);
        opacity: 0.1;
      }
      50% {
        transform: translateY(-20px) rotate(180deg);
        opacity: 0.3;
      }
    }
    
    .hero-content {
      max-width: 800px;
      position: relative;
      z-index: 2;
    }
    
    .hero-title {
      font-size: clamp(2.5rem, 5vw, 4.5rem);
      font-weight: 800;
      margin-bottom: 20px;
      line-height: 1.2;
      /* Updated hero title with gradient text like n8n.io */
      background: linear-gradient(135deg, #ffffff 0%, #e2e8f0 50%, #f97316 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      letter-spacing: -0.02em;
    }
    
    .hero-subtitle {
      font-size: clamp(1.1rem, 2.5vw, 1.5rem);
      color: rgba(255, 255, 255, 0.8);
      margin-bottom: 30px;
      line-height: 1.6;
    }
    
    .hero-stats {
      display: flex;
      justify-content: center;
      gap: 40px;
      margin: 40px 0;
      flex-wrap: wrap;
    }
    
    .stat-item {
      text-align: center;
      /* Added subtle background to stat items */
      background: rgba(255, 255, 255, 0.05);
      padding: 20px;
      border-radius: 16px;
      border: 1px solid rgba(99, 102, 241, 0.2);
      backdrop-filter: blur(10px);
      transition: all 0.3s ease;
    }

    .stat-item:hover {
      transform: translateY(-5px);
      background: rgba(255, 255, 255, 0.08);
      border-color: rgba(249, 115, 22, 0.4);
      box-shadow: 0 10px 30px rgba(99, 102, 241, 0.2);
    }
    
    .stat-number {
      font-size: 2.5rem;
      font-weight: 700;
      /* Updated stat number color to orange accent */
      color: #f97316;
      display: block;
      text-shadow: 0 0 20px rgba(249, 115, 22, 0.3);
    }
    
    .stat-label {
      font-size: 0.9rem;
      color: rgba(255, 255, 255, 0.7);
    }

    /* Flowing Button */
    .b2 {
      padding: 15px 35px;
      /* Updated button gradient to match n8n.io's orange theme */
      background: linear-gradient(-45deg, #f97316, #fb923c, #f97316, #ea580c);
      background-size: 300% 100%;
      color: #ffffff !important;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.8);
      font-size: clamp(1rem, 2vw, 1.2rem);
      font-weight: 600;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.3s ease;
      /* Updated button shadow to match orange theme */
      box-shadow: 0 4px 15px rgba(249, 115, 22, 0.3);
      animation: flow 3s ease-in-out infinite;
      text-decoration: none;
      display: inline-block;
      font-family: 'Inter', sans-serif;
      letter-spacing: 0.5px;
      margin: 20px 10px;
      min-width: 160px;
      text-align: center;
      white-space: nowrap;
      position: relative;
      overflow: hidden;
    }

    /* Added sophisticated hover effect like n8n.io */
    .b2::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
      transition: left 0.5s ease;
    }

    .b2:hover::before {
      left: 100%;
    }
    
    .b2:hover {
      transform: translateY(-3px) scale(1.02);
      box-shadow: 0 8px 25px rgba(249, 115, 22, 0.4);
      animation: reverseFlow 2s ease-in-out infinite;
      color: #ffffff !important;
    }
    
    .b2:active {
      transform: translateY(-1px) scale(0.98);
      color: #ffffff !important;
    }
    
    .b2:visited {
      color: #ffffff !important;
    }
    
    @keyframes flow {
      0%, 100% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
    }
    
    @keyframes reverseFlow {
      0%, 100% { background-position: 100% 50%; }
      50% { background-position: 0% 50%; }
    }

    /* Services Section */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 30px;
      margin-top: 50px;
    }
    
    .service-card {
      /* Updated service card styling to match n8n.io's clean card design */
      background: rgba(255, 255, 255, 0.05);
      backdrop-filter: blur(20px);
      border: 1px solid rgba(99, 102, 241, 0.2);
      border-radius: 20px;
      padding: 30px;
      text-align: center;
      transition: all 0.4s ease;
      position: relative;
      overflow: hidden;
    }
    
    .service-card::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      /* Updated card hover effect to match n8n.io's subtle animations */
      background: linear-gradient(90deg, transparent, rgba(99, 102, 241, 0.1), transparent);
      transition: left 0.6s ease;
    }
    
    .service-card:hover::before {
      left: 100%;
    }
    
    .service-card:hover {
      transform: translateY(-10px);
      /* Updated hover shadow to match purple theme */
      box-shadow: 0 20px 40px rgba(99, 102, 241, 0.2);
      border-color: rgba(249, 115, 22, 0.4);
      background: rgba(255, 255, 255, 0.08);
    }
    
    .service-icon {
      font-size: 3rem;
      /* Updated service icon color to orange accent */
      color: #f97316;
      margin-bottom: 20px;
      filter: drop-shadow(0 0 10px rgba(249, 115, 22, 0.3));
    }
    
    .service-title {
      font-size: 1.5rem;
      font-weight: 600;
      color: white;
      margin-bottom: 15px;
    }
    
    .service-description {
      color: rgba(255, 255, 255, 0.7);
      line-height: 1.6;
      font-size: 1rem;
    }

    /* About Section */
    .about-content {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 50px;
      align-items: center;
    }
    
    .about-text {
      font-size: 1.1rem;
      line-height: 1.8;
      color: rgba(255, 255, 255, 0.8);
      margin-bottom: 30px;
    }
    
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 15px;
    }
    
    .skill-item {
      /* Updated skill items to match n8n.io's modern card style */
      background: rgba(99, 102, 241, 0.1);
      padding: 15px;
      border-radius: 12px;
      text-align: center;
      font-weight: 500;
      border: 1px solid rgba(99, 102, 241, 0.2);
      position: relative;
      overflow: hidden;
      color: white;
      transition: all 0.3s ease;
      backdrop-filter: blur(10px);
    }
    
    .skill-item::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(249, 115, 22, 0.1), transparent);
      transition: left 0.5s ease;
    }
    
    .skill-item:hover {
      background: rgba(99, 102, 241, 0.15);
      border-color: rgba(249, 115, 22, 0.4);
      transform: translateY(-2px);
    }
    
    .skill-item:hover::before {
      left: 100%;
    }
    
    .about-image {
      background-image: url('https://storage.googleapis.com/msgsndr/HVEEXetWuJE82wi03sD0/media/68c5b647657c0d95fd76e8d6.jpeg');
      background-size: cover;
      background-position: center;
      height: 400px;
      border-radius: 20px;
      /* Updated image border to match purple theme */
      border: 2px solid rgba(99, 102, 241, 0.3);
      cursor: pointer;
      transition: all 0.4s ease;
      position: relative;
      overflow: hidden;
    }
    
    .about-image::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(99, 102, 241, 0.1);
      opacity: 0;
      transition: opacity 0.3s ease;
    }
    
    .about-image:hover {
      transform: scale(1.05);
      /* Updated hover shadow to match purple theme */
      box-shadow: 0 15px 30px rgba(99, 102, 241, 0.3);
      border-color: rgba(249, 115, 22, 0.6);
    }
    
    .about-image:hover::before {
      opacity: 1;
    }

    /* Testimonials Section */
    .testimonials-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
      gap: 30px;
    }
    
    .testimonial-card {
      /* Updated testimonial cards to match n8n.io's clean design */
      background: rgba(255, 255, 255, 0.05);
      padding: 30px;
      border-radius: 20px;
      border: 1px solid rgba(99, 102, 241, 0.2);
      position: relative;
      overflow: hidden;
      backdrop-filter: blur(20px);
      transition: all 0.4s ease;
    }
    
    .testimonial-card::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(99, 102, 241, 0.1), transparent);
      transition: left 0.6s ease;
    }
    
    .testimonial-card:hover::before {
      left: 100%;
    }
    
    .testimonial-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(99, 102, 241, 0.2);
      border-color: rgba(249, 115, 22, 0.4);
      background: rgba(255, 255, 255, 0.08);
    }
    
    .testimonial-text {
      font-size: 1.1rem;
      line-height: 1.6;
      color: rgba(255, 255, 255, 0.8);
      margin-bottom: 20px;
      font-style: italic;
    }
    
    .testimonial-author {
      display: flex;
      align-items: center;
      gap: 15px;
    }
    
    .author-avatar {
      width: 50px;
      height: 50px;
      /* Updated avatar gradient to match theme */
      background: linear-gradient(45deg, #f97316, #6366f1);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 1.2rem;
      color: white;
      box-shadow: 0 4px 15px rgba(249, 115, 22, 0.3);
    }
    
    .author-info h4 {
      color: white;
      font-weight: 600;
    }
    
    .author-info p {
      color: #f97316;
      font-size: 0.9rem;
    }
    
    .stars {
      color: #f97316;
      margin-bottom: 15px;
      filter: drop-shadow(0 0 5px rgba(249, 115, 22, 0.3));
    }

    /* Contact Section */
    .contact-content {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 50px;
    }
    
    .contact-info {
      display: flex;
      flex-direction: column;
      gap: 30px;
    }
    
    .contact-item {
      display: flex;
      align-items: center;
      gap: 20px;
      position: relative;
      overflow: hidden;
      padding: 20px;
      border-radius: 16px;
      /* Updated contact items to match n8n.io's card style */
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(99, 102, 241, 0.2);
      backdrop-filter: blur(20px);
      transition: all 0.3s ease;
    }
    
    .contact-item::before {
      content: '';
      position: absolute;
      top: 0;
      left: -100%;
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(99, 102, 241, 0.1), transparent);
      transition: left 0.5s ease;
    }
    
    .contact-item:hover {
      background: rgba(255, 255, 255, 0.08);
      border-color: rgba(249, 115, 22, 0.4);
      transform: translateY(-2px);
    }
    
    .contact-item:hover::before {
      left: 100%;
    }
    
    .contact-icon {
      width: 50px;
      height: 50px;
      background: linear-gradient(45deg, #f97316, #6366f1);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      box-shadow: 0 4px 15px rgba(249, 115, 22, 0.3);
    }
    
    .contact-item h4 {
      color: white;
      font-weight: 600;
      margin-bottom: 5px;
    }
    
    .contact-item p {
      color: rgba(255, 255, 255, 0.7);
    }
    
    .contact-form {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }
    
    .form-group {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    
    .form-group label {
      color: #f97316;
      font-weight: 500;
    }
    
    .form-group input,
    .form-group textarea {
      /* Updated form inputs to match n8n.io's modern input style */
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(99, 102, 241, 0.2);
      border-radius: 12px;
      padding: 15px;
      color: white;
      font-family: 'Inter', sans-serif;
      transition: all 0.3s ease;
      backdrop-filter: blur(10px);
    }
    
    .form-group input::placeholder,
    .form-group textarea::placeholder {
      color: rgba(255, 255, 255, 0.5);
    }
    
    .form-group input:focus,
    .form-group textarea:focus {
      outline: none;
      border-color: #f97316;
      background: rgba(255, 255, 255, 0.08);
      box-shadow: 0 0 0 3px rgba(249, 115, 22, 0.1);
    }
    
    .form-group textarea {
      resize: vertical;
      min-height: 120px;
    }

    /* Footer */
    .footer {
      /* Updated footer background to match theme */
      background: linear-gradient(135deg, #0f0f23 0%, #1a1a2e 100%);
      padding: 50px 20px 20px;
      border-top: 1px solid rgba(99, 102, 241, 0.2);
    }
    
    .footer-content {
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 40px;
      margin-bottom: 30px;
    }
    
    .footer-section h3 {
      color: #f97316;
      margin-bottom: 20px;
      font-size: 1.3rem;
    }
    
    .footer-section p,
    .footer-section a {
      color: rgba(255, 255, 255, 0.7);
      text-decoration: none;
      line-height: 1.6;
      transition: color 0.3s ease;
    }
    
    .footer-section a:hover {
      color: #f97316;
    }
    
    .social-links {
      display: flex;
      gap: 15px;
      margin-top: 20px;
    }
    
    .social-link {
      width: 50px;
      height: 50px;
      /* Updated social links to match n8n.io's modern button style */
      background: rgba(99, 102, 241, 0.2);
      border: 2px solid rgba(99, 102, 241, 0.4);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #f97316;
      text-decoration: none;
      transition: all 0.4s ease;
      font-size: 1.2rem;
      position: relative;
      overflow: hidden;
      backdrop-filter: blur(10px);
    }
    
    .social-link::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: linear-gradient(45deg, #f97316, #6366f1);
      opacity: 0;
      transition: opacity 0.3s ease;
      z-index: 1;
    }
    
    .social-link i {
      position: relative;
      z-index: 2;
      transition: all 0.3s ease;
    }
    
    .social-link:hover {
      background: rgba(249, 115, 22, 0.2);
      color: white;
      transform: translateY(-5px) scale(1.05);
      box-shadow: 0 10px 25px rgba(249, 115, 22, 0.4);
      border-color: #f97316;
    }
    
    .social-link:hover::before {
      opacity: 1;
    }
    
    .social-link:hover i {
      color: white;
      transform: scale(1.1);
    }
    
    .footer-bottom {
      text-align: center;
      padding-top: 20px;
      border-top: 1px solid rgba(99, 102, 241, 0.1);
      color: rgba(255, 255, 255, 0.7);
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      .nav-menu {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        width: 100%;
        background: rgba(15, 15, 35, 0.98);
        backdrop-filter: blur(20px);
        border-top: 1px solid rgba(99, 102, 241, 0.3);
        flex-direction: column;
        padding: 20px;
        gap: 20px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
      }
      
      .nav-menu.active {
        display: flex;
      }
      
      .mobile-menu-btn {
        display: flex;
      }
      
      .hero-stats {
        gap: 20px;
      }
      
      .stat-number {
        font-size: 2rem;
      }
      
      .about-content,
      .contact-content {
        grid-template-columns: 1fr;
        gap: 30px;
      }
      
      .services-grid,
      .testimonials-grid {
        grid-template-columns: 1fr;
      }
      
      .skills-grid {
        grid-template-columns: 1fr;
      }
      
      .section {
        padding: 60px 15px;
      }
      
      .b2 {
        padding: 14px 30px;
        font-size: 1rem;
        margin: 15px 5px;
        min-width: 140px;
      }
      
      .custom-cursor,
      .particle {
        display: none !important;
      }
      
      .social-link {
        width: 45px;
        height: 45px;
        font-size: 1.1rem;
      }
    }
    
    @media (max-width: 480px) {
      .hero {
        padding: 80px 15px 30px;
      }
      
      .b2 {
        padding: 12px 25px;
        font-size: 0.95rem;
        margin: 10px 5px;
        min-width: 120px;
      }
      
      .service-card,
      .testimonial-card {
        padding: 20px;
      }
      
      .section {
        padding: 50px 10px;
      }
    }
    
    @media (max-width: 360px) {
      .b2 {
        padding: 10px 20px;
        font-size: 0.9rem;
        margin: 8px 3px;
        min-width: 100px;
      }
    }
  </style>

  <!-- Custom cursor element -->
  <div class="custom-cursor"></div>
  
  <!-- Header -->
  <header class="header">
    <nav class="nav-container">
      <div class="logo">GHL Expert</div>
      <ul class="nav-menu">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#testimonials">Testimonials</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
      <button class="mobile-menu-btn">
        <div class="hamburger-line"></div>
        <div class="hamburger-line"></div>
        <div class="hamburger-line"></div>
      </button>
    </nav>
  </header>
  
  <!-- Hero Section -->
  <section id="home" class="hero">
    <div class="particles"></div>
    
    <div class="hero-content">
      <h1 class="hero-title">GoHighLevel Specialist</h1>
      <p class="hero-subtitle">Expert in Automations, AI, Workflows, Funnels & Lead Nurturing</p>
      
      <div class="hero-stats">
        <div class="stat-item">
          <span class="stat-number" data-target="500">0</span>
          <span class="stat-label">Projects Completed</span>
        </div>
        <div class="stat-item">
          <span class="stat-number" data-target="98">0</span>
          <span class="stat-label">Client Satisfaction</span>
        </div>
        <div class="stat-item">
          <span class="stat-number" data-target="5">0</span>
          <span class="stat-label">Years Experience</span>
        </div>
      </div>
      
      <a href="#contact" class="b2">Get Started Today</a>
      <a href="#services" class="b2">View Services</a>
    </div>
  </section>
  
  <!-- About Section -->
  <section id="about" class="section about">
    <div class="particles"></div>
    <h2 class="section-title">About Me</h2>
    <p class="section-subtitle">Your trusted GoHighLevel expert with proven results</p>
    
    <div class="about-content">
      <div>
        <p class="about-text">
          With over 5 years of experience in marketing automation and GoHighLevel expertise, I help businesses transform their operations through intelligent automation and strategic implementation.
        </p>
        <p class="about-text">
          I specialize in creating comprehensive solutions that not only automate your processes but also enhance customer experience and drive measurable growth. From complex workflow automations to AI-powered chatbots, I deliver results that matter.
        </p>
        
        <div class="skills-grid">
          <div class="skill-item">GoHighLevel Expert</div>
          <div class="skill-item">Workflow Automation</div>
          <div class="skill-item">AI Integration</div>
          <div class="skill-item">Funnel Building</div>
          <div class="skill-item">A2P Messaging</div>
          <div class="skill-item">Lead Nurturing</div>
          <div class="skill-item">Zapier Integration</div>
          <div class="skill-item">Backend Development</div>
        </div>
      </div>
      
      <div class="about-image" onclick="scrollToHome()"></div>
    </div>
  </section>

  <!-- Services Section -->
  <section id="services" class="section">
    <div class="particles"></div>
    <h2 class="section-title">My Services</h2>
    <p class="section-subtitle">Comprehensive GoHighLevel solutions to automate and scale your business</p>
    
    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">🤖</div>
        <h3 class="service-title">Workflow Automations</h3>
        <p class="service-description">Custom automation sequences that nurture leads and convert prospects automatically, saving you time and increasing conversions.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">🧠</div>
        <h3 class="service-title">AI Integration</h3>
        <p class="service-description">Smart AI-powered chatbots and automated responses for 24/7 customer engagement and lead qualification.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">🎯</div>
        <h3 class="service-title">Sales Funnels</h3>
        <p class="service-description">High-converting funnels designed to maximize your revenue and customer acquisition with proven strategies.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">📱</div>
        <h3 class="service-title">A2P Messaging</h3>
        <p class="service-description">Professional SMS and messaging campaigns that reach your audience effectively with compliance and deliverability.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">🌐</div>
        <h3 class="service-title">Websites & Landing Pages</h3>
        <p class="service-description">Responsive, conversion-optimized websites and landing pages that capture leads and drive sales.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">📅</div>
        <h3 class="service-title">Calendar & Booking</h3>
        <p class="service-description">Automated appointment scheduling systems that streamline your booking process and reduce no-shows.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">🔄</div>
        <h3 class="service-title">Lead Nurturing</h3>
        <p class="service-description">Sophisticated lead nurturing campaigns that build relationships and guide prospects through your sales process.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">⚡</div>
        <h3 class="service-title">Zapier Integration</h3>
        <p class="service-description">Seamless integrations with 5000+ apps through Zapier to connect your entire business ecosystem.</p>
      </div>
      
      <div class="service-card">
        <div class="service-icon">🗂️</div>
        <h3 class="service-title">CRM Setup & Management</h3>
        <p class="service-description">Complete CRM configuration and optimization to organize contacts, track interactions, and manage your sales pipeline effectively.</p>
      </div>
    </div>
  </section>
  
  <!-- Testimonials Section -->
  <section id="testimonials" class="section">
    <div class="particles"></div>
    <h2 class="section-title">Client Testimonials</h2>
    <p class="section-subtitle">What my clients say about working with me</p>
    
    <div class="testimonials-grid">
      <div class="testimonial-card">
        <div class="stars">★★★★★</div>
        <p class="testimonial-text">
          "Incredible work! The automation workflows increased our lead conversion by 300%. The AI chatbot handles customer inquiries 24/7, and our team can focus on closing deals."
        </p>
        <div class="testimonial-author">
          <div class="author-avatar">SM</div>
          <div class="author-info">
            <h4>Sarah Mitchell</h4>
            <p>CEO, Digital Marketing Agency</p>
          </div>
        </div>
      </div>
      
      <div class="testimonial-card">
        <div class="stars">★★★★★</div>
        <p class="testimonial-text">
          "The sales funnel and A2P messaging system transformed our business. We went from manual follow-ups to fully automated sequences that nurture leads perfectly."
        </p>
        <div class="testimonial-author">
          <div class="author-avatar">MJ</div>
          <div class="author-info">
            <h4>Michael Johnson</h4>
            <p>Founder, Real Estate Firm</p>
          </div>
        </div>
      </div>
      
      <div class="testimonial-card">
        <div class="stars">★★★★★</div>
        <p class="testimonial-text">
          "Professional, knowledgeable, and delivers on time. The Zapier integrations connected all our tools seamlessly. Our productivity increased by 250%!"
        </p>
        <div class="testimonial-author">
          <div class="author-avatar">EW</div>
          <div class="author-info">
            <h4>Emily Wilson</h4>
            <p>Operations Manager, SaaS Company</p>
          </div>
        </div>
      </div>
    </div>
  </section>
  
  <!-- Contact Section -->
  <section id="contact" class="section contact">
    <div class="particles"></div>
    <h2 class="section-title">Get In Touch</h2>
    <p class="section-subtitle">Ready to automate and scale your business? Let's discuss your project</p>
    
    <div class="contact-content">
      <div class="contact-info">
        <div class="contact-item">
          <div class="contact-icon">📧</div>
          <div>
            <h4>Email</h4>
            <p>gonzagabreaker0@gmail.com</p>
          </div>
        </div>
        
        <div class="contact-item">
          <div class="contact-icon">💬</div>
          <div>
            <h4>WhatsApp</h4>
            <p>+63 9488604019</p>
          </div>
        </div>
        
        <div class="contact-item">
          <div class="contact-icon">⏰</div>
          <div>
            <h4>Available 24/7</h4>
          </div>
        </div>
      </div>
      
      <form class="contact-form" id="contactForm">
        <div class="form-group">
          <label for="name">Full Name</label>
          <input type="text" id="name" name="name" required>
        </div>
        
        <div class="form-group">
          <label for="email">Email Address</label>
          <input type="email" id="email" name="email" required>
        </div>
        
        <div class="form-group">
          <label for="service">Service Needed</label>
          <input type="text" id="service" name="service" placeholder="e.g., Workflow Automation, AI Integration">
        </div>
        
        <div class="form-group">
          <label for="message">Project Details</label>
          <textarea id="message" name="message" placeholder="Tell me about your project and goals..." required></textarea>
        </div>
        
        <button type="submit" class="b2">Send Message</button>
      </form>
    </div>
  </section>
  
  <!-- Footer -->
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-section">
        <h3>GHL Expert</h3>
        <p>Your trusted GoHighLevel specialist for automation, AI integration, and business growth solutions.</p>
        
        <div class="social-links">
          <a href="https://www.facebook.com/breaker.gonzaga.96" class="social-link" target="_blank"><i class="fab fa-facebook"></i></a>
          <a href="https://www.instagram.com/kergonzaga/" class="social-link" target="_blank"><i class="fab fa-instagram"></i></a>
          <a href="https://web.whatsapp.com/" class="social-link" target="_blank"><i class="fab fa-whatsapp"></i></a>
          <a href="https://www.linkedin.com/in/breaker-gonzaga-b08669332/" class="social-link" target="_blank"><i class="fab fa-linkedin"></i></a>
          <a href="https://teams.live.com/dl/launcher/launcher.html?url=%2F_%23%2Fl%2Fskype%2Finvite%2FxLrJ9TPzbpZi&type=skype&deeplinkId=fc5160d5-2a2c-4399-9c59-de6d1a2b2a43&directDl=true&msLaunch=true&enableMobilePage=true&suppressPrompt=true" class="social-link" target="_blank"><i class="fab fa-skype"></i></a>
        </div>
      </div>
      
      <div class="footer-section">
        <h3>Services</h3>
        <p><a href="#services">Workflow Automations</a></p>
        <p><a href="#services">AI Integration</a></p>
        <p><a href="#services">Sales Funnels</a></p>
        <p><a href="#services">A2P Messaging</a></p>
      </div>
      
      <div class="footer-section">
        <h3>Quick Links</h3>
        <p><a href="#about">About</a></p>
        <p><a href="#testimonials">Testimonials</a></p>
        <p><a href="#contact">Contact</a></p>
        <p><a href="https://drive.google.com/file/d/1Cu1NPxJ-4-YpfcVu1S5IkNZf7fNK--vd/view?usp=sharing" target="_blank">MY CV</a></p>
      </div>
      
      <div class="footer-section">
        <h3>Contact Info</h3>
        <p>gonzagabreaker0@gmail.com</p>
        <p>+63 9488604019</p>
        <p>Available 24/7</p>
      </div>
    </div>
    
    <div class="footer-bottom">
      <p>&copy; 2025 GHL Expert. All rights reserved. | Transforming businesses through intelligent automation.</p>
    </div>
  </footer>
  
  <script>

    // Initialize EmailJS
    (function () {
      emailjs.init("viPQLJ9g4-V1BHMtX");
    })();

    // EmailJS form submission
    function sendEmail(event) {
      event.preventDefault();
      
      const form = event.target;
      const templateParams = {
        name: form.name.value,
        email: form.email.value,
        service: form.service.value,
        message: form.message.value
      };
      
      emailjs.send("service_jokdrze", "template_ma5rf07", templateParams)
        .then(() => {
          alert('Thank you for your message! Redirecting to schedule a call...');
          window.open("https://calendly.com/gonzagabreaker0/30min", "_blank");
          form.reset();
        })
        .catch((error) => {
          console.error("EmailJS Error:", error);
          alert("Oops! Something went wrong. Please try again.");
        });
    }

    function scrollToHome() {
      document.getElementById('home').scrollIntoView({
        behavior: 'smooth',
        block: 'start'
      });
    }

    // Custom cursor functionality - only on desktop
    const cursor = document.querySelector('.custom-cursor');
    const hoverElements = document.querySelectorAll('a, button, .service-card, .testimonial-card, .contact-item, .skill-item');
    
    if (window.innerWidth > 768) {
      document.addEventListener('mousemove', (e) => {
        if (cursor) {
          cursor.style.left = e.clientX + 'px';
          cursor.style.top = e.clientY + 'px';
        }
      });
      
      hoverElements.forEach(el => {
        el.addEventListener('mouseenter', () => cursor && cursor.classList.add('hover'));
        el.addEventListener('mouseleave', () => cursor && cursor.classList.remove('hover'));
      });
    }

    // Counter animation
    function animateCounter(element, target, duration = 2000) {
      let start = 0;
      const increment = target / (duration / 16);
      
      function updateCounter() {
        start += increment;
        if (start < target) {
          element.textContent = Math.floor(start) + (target === 98 ? '%' : target === 500 ? '+' : '+');
          requestAnimationFrame(updateCounter);
        } else {
          element.textContent = target + (target === 98 ? '%' : target === 500 ? '+' : '+');
        }
      }
      updateCounter();
    }
    
    // Intersection observer for counter animation
    const heroObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const statNumbers = document.querySelectorAll('.stat-number');
          statNumbers.forEach(stat => {
            const target = parseInt(stat.getAttribute('data-target'));
            animateCounter(stat, target);
          });
          heroObserver.unobserve(entry.target);
        }
      });
    });
    
    heroObserver.observe(document.querySelector('.hero'));
    
    // Create floating particles - only on desktop
    function createParticles() {
      if (window.innerWidth <= 768) return;
      
      const particlesContainers = document.querySelectorAll('.particles');
      if (!particlesContainers.length) return;
      
      particlesContainers.forEach(container => {
        const particleCount = 30;
        
        for (let i = 0; i < particleCount; i++) {
          const particle = document.createElement('div');
          particle.className = 'particle';
          
          const size = Math.random() * 4 + 2;
          particle.style.width = size + 'px';
          particle.style.height = size + 'px';
          particle.style.left = Math.random() * 100 + '%';
          particle.style.top = Math.random() * 100 + '%';
          particle.style.animationDelay = Math.random() * 6 + 's';
          particle.style.animationDuration = (Math.random() * 4 + 4) + 's';
          
          container.appendChild(particle);
        }
      });
    }
    
    createParticles();
    
    // Smooth scrolling for navigation links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          target.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
          });
        }
      });
    });
    
    // Mobile menu toggle
    const mobileMenuBtn = document.querySelector('.mobile-menu-btn');
    const navMenu = document.querySelector('.nav-menu');
    
    mobileMenuBtn.addEventListener('click', () => {
      mobileMenuBtn.classList.toggle('active');
      navMenu.classList.toggle('active');
    });
    
    // Close mobile menu when clicking on a link
    document.querySelectorAll('.nav-menu a').forEach(link => {
      link.addEventListener('click', () => {
        mobileMenuBtn.classList.remove('active');
        navMenu.classList.remove('active');
      });
    });
    
    // Header scroll effect
    window.addEventListener('scroll', () => {
      const header = document.querySelector('.header');
      if (window.scrollY > 100) {
        header.style.background = 'rgba(15, 15, 35, 0.98)';
      } else {
        header.style.background = 'rgba(15, 15, 35, 0.95)';
      }
    });
    
    // Form submission
    document.getElementById('contactForm').addEventListener('submit', sendEmail);
    
  </script>
<script async type='module' src='https://interfaces.zapier.com/assets/web-components/zapier-interfaces/zapier-interfaces.esm.js'></script>
<zapier-interfaces-chatbot-embed is-popup='true' chatbot-id='cmfodzkgg0013c6b4z1tk6ges'></zapier-interfaces-chatbot-embed>
</div>

</body>
</html>
