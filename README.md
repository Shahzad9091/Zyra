First we made a repo
the simple fromt end code # Zyra
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zyra | Rental Marketplace</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        :root { --primary-color: #2c3e50; --accent-color: #3498db; }
        .hero { background: #f8f9fa; padding: 80px 0; border-bottom: 2px solid #eee; }
        .btn-zyra { background-color: var(--accent-color); color: white; border-radius: 25px; }
    </style>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">ZYRA</a>
            <div class="d-flex">
                <button class="btn btn-outline-light btn-sm me-2">Login</button>
                <button class="btn btn-zyra btn-sm">List Item</button>
            </div>
        </div>
    </nav>

    <section class="hero text-center">
        <div class="container">
            <h1 class="display-5 fw-bold">Don't Buy It, Rent It.</h1>
            <p class="lead text-muted">A secure marketplace for tools, furniture, and more.</p>
            <div class="row justify-content-center mt-4">
                <div class="col-md-6">
                    <input type="text" class="form-control form-control-lg rounded-pill" placeholder="What do you need today?">
                </div>
            </div>
        </div>
    </section>

    <div class="container my-5">
        <h4 class="mb-4">Popular Categories</h4>
        <div class="row g-3">
            <div class="col-6 col-md-3"><div class="p-4 border text-center rounded">🛠️ Tools</div></div>
            <div class="col-6 col-md-3"><div class="p-4 border text-center rounded">🛋️ Furniture</div></div>
            <div class="col-6 col-md-3"><div class="p-4 border text-center rounded">📷 Electronics</div></div>
            <div class="col-6 col-md-3"><div class="p-4 border text-center rounded">🏗️ Machinery</div></div>
        </div>
    </div>
</body>
</html>


then make a fire base account for backend title it same as name zyra


then enable authentication 
here we add a test number and in free quota we have 10 msg per day.

after this we create a firestore database in test mode
Install Firebase CLI globally in your codespace
npm install -g firebase-tools

# Login to your Google account (this will open a browser link)
firebase login --no-localhost

