<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create New Wiki Page</title>
    <style>
        :root {
            --primary-color: #0366d6;
            --bg-color: #f6f8fa;
            --border-color: #e1e4e8;
            --text-color: #24292e;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.5;
            margin: 0;
            padding: 40px 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            padding: 30px;
            border-radius: 6px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            border: 1px solid var(--border-color);
        }

        h1 {
            margin-top: 0;
            font-size: 24px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
            margin-bottom: 20px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
        }

        input[type="text"], textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            font-size: 14px;
            box-sizing: border-box; /* Ensures padding doesn't affect 100% width */
            font-family: inherit;
        }

        input[type="text"]:focus, textarea:focus {
            outline: none;
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(3, 102, 214, 0.3);
        }

        textarea {
            resize: vertical;
            min-height: 300px;
            font-family: "Courier New", Courier, monospace; /* Good for Markdown */
        }

        .help-text {
            font-size: 12px;
            color: #586069;
            margin-top: 5px;
        }

        .actions {
            display: flex;
            gap: 10px;
            margin-top: 30px;
            border-top: 1px solid var(--border-color);
            padding-top: 20px;
        }

        button {
            padding: 8px 16px;
            font-size: 14px;
            font-weight: 600;
            border-radius: 4px;
            cursor: pointer;
            border: 1px solid transparent;
        }

        .btn-primary {
            background-color: #2ea44f;
            color: white;
        }

        .btn-primary:hover {
            background-color: #2c974b;
        }

        .btn-secondary {
            background-color: #fafbfc;
            color: var(--text-color);
            border-color: rgba(27,31,35,0.15);
        }

        .btn-secondary:hover {
            background-color: #f3f4f6;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Create a New Wiki Page</h1>
        
        <form id="wikiForm">
            <div class="form-group">
                <label for="pageTitle">Page Title</label>
                <input type="text" id="pageTitle" name="title" placeholder="e.g., System Architecture, Employee Handbook..." required>
            </div>

            <div class="form-group">
                <label for="pageContent">Content</label>
                <textarea id="pageContent" name="content" placeholder="# Write your markdown content here..." required></textarea>
                <div class="help-text">You can use Markdown to format your page (e.g., **bold**, # headings, - lists).</div>
            </div>

            <div class="form-group">
                <label for="pageTags">Tags / Categories (Optional)</label>
                <input type="text" id="pageTags" name="tags" placeholder="e.g., engineering, documentation, onboarding">
            </div>

            <div class="form-group">
                <label for="pageSummary">Edit Summary</label>
                <input type="text" id="pageSummary" name="summary" placeholder="Briefly describe what you created (e.g., 'Initial page creation')">
            </div>

            <div class="actions">
                <button type="submit" class="btn-primary">Publish Page</button>
                <button type="button" class="btn-secondary" onclick="cancelEdit()">Cancel</button>
            </div>
        </form>
    </div>

    <script>
        // Handle form submission
        document.getElementById('wikiForm').addEventListener('submit', function(event) {
            event.preventDefault(); // Prevents the page from reloading
            
            // Gather the data from the form
            const pageData = {
                title: document.getElementById('pageTitle').value,
                content: document.getElementById('pageContent').value,
                tags: document.getElementById('pageTags').value,
                summary: document.getElementById('pageSummary').value
            };

            console.log("Saving new wiki page:", pageData);
            alert(`Success! "${pageData.title}" is ready to be sent to your backend.`);
            
            // In a real app, you would send this data to your Python/Node backend here using fetch()
            /*
            fetch('/api/wiki/create', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(pageData)
            }).then(response => {
                // Redirect to the new page
            });
            */
        });

        function cancelEdit() {
            if (confirm("Are you sure you want to cancel? Any unsaved changes will be lost.")) {
                // Redirect back to the wiki home or previous page
                console.log("User cancelled page creation.");
                // window.location.href = '/wiki/home'; 
            }
        }
    </script>

</body>
</html>