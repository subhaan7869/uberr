# Correct Deployment Commands

## Working Node.js Commands

### Step 1: Test npm (without version check)
```cmd
cd "C:\Program Files\nodejs"
node.exe "C:\Program Files\nodejs\node_modules\npm\bin\npm" --version
```

### Step 2: Install vercel globally
```cmd
cd "C:\Program Files\nodejs"
node.exe "C:\Program Files\nodejs\node_modules\npm\bin\npm" install -g vercel
```

### Step 3: Test vercel installation
```cmd
cd "C:\Program Files\nodejs"
node.exe "C:\Program Files\nodejs\node_modules\.bin\vercel" --version
```

### Step 4: Deploy to Vercel
```cmd
cd "C:\Program Files\nodejs"
node.exe "C:\Program Files\nodejs\node_modules\.bin\vercel" --prod
```

## Alternative: Use npm.cmd directly
```cmd
cd "C:\Program Files\nodejs"
"C:\Program Files\nodejs\node_modules\npm\bin\npm.cmd" install -g vercel
```

## Key Points:
- Use full paths with quotes
- Use node.exe directly, not just "node"
- Use npm from the bin folder, not the npm.cmd wrapper
- Try each command separately to isolate issues

## If CLI Still Fails:
Use Vercel Web Dashboard at https://vercel.com/dashboard
