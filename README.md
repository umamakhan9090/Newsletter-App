# Newsletter-App
this is app is made by me
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Newsletter App</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">

    <style>
        /* Custom CSS to override/supplement Bootstrap */
        body {![ii](https://github.com/user-attachments/assets/85e62feb-5b0d-4bde-bcf5-435a82070d3d)

            font-family: 'Poppins', sans-serif;
            color: #4a4a4a;
        }
        .hero h1 {
            color: #2e7d32;
        }
        .btn-success {
            background-color: #2e7d32 !important;
            border-color: #2e7d32 !important;
        }
        .btn-warning {
            background-color: #f7b731 !important;
            border-color: #f7b731 !important;
        }
        .navbar-brand {
            font-size: 1.5rem;
        }
        .rounded-pill {
            border-radius: 50px !important;
        }
        .bg-light {
            background-color: #f7f9f7 !important;
        }
        .text-secondary {
            color: #555 !important;
        }
        .footer-bottom-bar {
            background-color: #2e7d32;
        }
        .footer-bottom-bar a {
            text-decoration: none;
            font-size: 0.9rem;
        }
        .footer-bottom-bar p {
            font-size: 0.9rem;
        }
        .footer-bottom-bar h5 {
            font-size: 1.25rem;
        }
        .footer-bottom-bar .text-white {
            color: white !important;
        }
        @media (max-width: 767px) {
            .footer-bottom-bar .d-flex {
                text-align: center;
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

    <header class="bg-white shadow-sm py-3">
        <div class="container">
            <nav class="navbar navbar-expand-lg navbar-light">
                <a class="navbar-brand text-success fw-bold" href="#">Newsletter.App</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
                    <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                        <li class="nav-item"><a class="nav-link text-dark" href="#">How it works</a></li>
                        <li class="nav-item"><a class="nav-link text-dark" href="#">Why Newsletter.App?</a></li>
                        <li class="nav-item"><a class="nav-link text-dark" href="#">Pricing</a></li>
                        <li class="nav-item"><a class="nav-link text-dark" href="#">Blog</a></li>
                    </ul>
                    <a href="#" class="btn btn-success fw-bold" data-bs-toggle="modal" data-bs-target="#loginModal">Login</a>
                </div>
            </nav>
        </div>
    </header>

    <main>
        <section class="hero py-5">
            <div class="container">
                <div class="row align-items-center">
                    <div class="col-lg-6 col-md-12 text-center text-lg-start mb-4 mb-lg-0">
                        <h1 class="display-4 fw-bold">Bring back the joy of reading newsletters</h1>
                        <p class="lead text-muted">Curate, subscribe and manage all your favorite newsletters in one place.</p>
                        <a href="#" class="btn btn-warning fw-bold text-white px-4 py-2 rounded-pill">Get Now</a>
                    </div>
                    <div class="col-lg-6 col-md-12 text-center">
                        <img src="./1.png" alt="Illustration of managing newsletters" class="img-fluid">
                    </div>
                </div>
            </div>
        </section>

        <section class="bg-light py-5">
            <div class="container">
                <div class="text-center mb-5">
                    <h2 class="display-5 fw-bold">Why Newsletter-App? How to enjoy your feed?</h2>
                    <p class="lead text-muted">Be ready for an amazing experience.</p>
                </div>
                <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4 text-center">
                            <h3 class="card-title h5 fw-bold">Kill The Spam</h3>
                            <p class="card-text text-muted">Our powerful filters will help you subscribe to newsletters, with zero worries about spam.</p>
                        </div>
                    </div>
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4 text-center">
                            <h3 class="card-title h5 fw-bold">One-Click Unsubscribe</h3>
                            <p class="card-text text-muted">Easily unsubscribe from unwanted newsletters whenever you're ready.</p>
                        </div>
                    </div>
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4 text-center">
                            <h3 class="card-title h5 fw-bold">100% Secure</h3>
                            <p class="card-text text-muted">We take privacy and data security very seriously. Your information is safe with us.</p>
                        </div>
                    </div>
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4 text-center">
                            <h3 class="card-title h5 fw-bold">Centralize Your Feed</h3>
                            <p class="card-text text-muted">Group newsletters into folders and topics for an easy and more personalized reading experience.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="py-5">
            <div class="container">
                <div class="text-center mb-5">
                    <h2 class="display-5 fw-bold">Join 1000+ Happy Premium Users</h2>
                </div>
                <div class="row row-cols-1 row-cols-md-3 g-4">
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4">
                            <p class="card-text fst-italic text-muted">"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."</p>
                            <div class="d-flex align-items-center mt-3">
                                <img src="https://randomuser.me/api/portraits/women/68.jpg" class="rounded-circle me-3" alt="User 1">
                                <div>
                                    <h5 class="fw-bold mb-0">lily</h5>
                                    <span class="text-muted">boss</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4">
                            <p class="card-text fst-italic text-muted">"Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."</p>
                            <div class="d-flex align-items-center mt-3">
                                <img src="https://randomuser.me/api/portraits/men/32.jpg" class="rounded-circle me-3" alt="User 2">
                                <div>
                                    <h5 class="fw-bold mb-0">john</h5>
                                    <span class="text-muted">freelancer</span>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col">
                        <div class="card h-100 border-0 shadow-sm p-4">
                            <p class="card-text fst-italic text-muted">"Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur."</p>
                            <div class="d-flex align-items-center mt-3">
                                <img src="https://randomuser.me/api/portraits/women/44.jpg" class="rounded-circle me-3" alt="User 3">
                                <div>
                                    <h5 class="fw-bold mb-0">Umati</h5>
                                    <span class="text-muted">CEO</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section class="bg-dark text-white rounded-4 p-5 my-5 mx-auto" style="max-width: 1100px;">
            <div class="row align-items-center">
                <div class="col-lg-6 col-md-12 mb-4 mb-lg-0">
                    <h2 class="display-5 fw-bold">Bring back the joy of reading newsletters</h2>
                    <p class="lead">Read valuable, high-quality content based on your interest and expertise.</p>
                    <a href="#" class="btn btn-warning fw-bold text-white px-4 py-2 rounded-pill">Get Started</a>
                </div>
                <div class="col-lg-6 col-md-12 text-center">
                    <img src="./2.jpg" alt="Illustration of newsletter interface" class="img-fluid">
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-light pt-5 pb-3">
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4">
                    <h5 class="fw-bold text-success">Get Started</h5>
                    <ul class="list-unstyled">
                        <li><a href="#" class="text-secondary">Blog</a></li>
                        <li><a href="#" class="text-secondary">Site Map</a></li>
                        <li><a href="#" class="text-secondary">F.A.Q.</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h5 class="fw-bold text-success">Pricing</h5>
                    <ul class="list-unstyled">
                        <li><a href="#" class="text-secondary">Bronze</a></li>
                        <li><a href="#" class="text-secondary">Silver</a></li>
                        <li><a href="#" class="text-secondary">Gold</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h5 class="fw-bold text-success">Follow</h5>
                    <ul class="list-unstyled">
                        <li><a href="#https://www.facebook.com/" class="text-secondary">Facebook</a></li>
                        <li><a href="https://pk.linkedin.com/" class="text-secondary">LinkedIn</a></li>
                        <li><a href="tiwther.com" class="text-secondary">Twitter</a></li>
                    </ul>
                </div>
            </div>
            <div class="text-muted text-center small my-4">
                <p>Data is a real-time snapshot *Data is delayed at least 15 minutes. Global Dives and natural product, Market and Analysis</p>
            </div>
            <div class="footer-bottom-bar text-white py-3">
                <div class="d-flex flex-column flex-md-row justify-content-md-between align-items-center">
                    <div class="text-center text-md-start mb-2 mb-md-0">
                        <a href="#" class="text-white me-3">Privacy Policy</a>
                        <a href="#" class="text-white me-3">Personal Information</a>
                        <a href="#" class="text-white">Terms of Service</a>
                    </div>
                    <div class="d-flex align-items-center text-center text-md-end">
                        <p class="mb-0 me-2">2021</p>
                        <h5 class="mb-0 fw-bold">NEWSLETTER<sup class="small">APP</sup></h5>
                    </div>
                </div>
            </div>
        </div>
    </footer>

    <div class="modal fade" id="loginModal" tabindex="-1" aria-labelledby="loginModalLabel" aria-hidden="true">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="loginModalLabel">Login</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <form>
                        <div class="mb-3">
                            <label for="email" class="form-label">Email address</label>
                            <input type="email" class="form-control" id="email" placeholder="e.g. your_email@example.com" required>
                        </div>
                        <div class="mb-3">
                            <label for="password" class="form-label">Password</label>
                            <input type="password" class="form-control" id="password" placeholder="Enter your password" required>
                        </div>
                        <div class="mb-3 text-end">
                            <a href="#" class="text-decoration-none">Forgot password?</a>
                        </div>
                        <div class="d-grid gap-2">
                            <button type="submit" class="btn btn-success fw-bold">Log in</button>
                            <button type="button" class="btn btn-outline-dark">Sign in with Google</button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
