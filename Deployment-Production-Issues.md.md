# Deployment and Production Issues

## Production Deployment Failures

### Environment Configuration Problems

**Problem**: Application fails to start or behaves differently in production

**Symptoms**:
```bash
"Environment variable not found" errors
Database connection failures in production
SSL/HTTPS issues
Static file serving problems
```

**Solutions**:

**Production Environment Checklist**
```javascript
// production-validator.js
class ProductionValidator {
  constructor() {
    this.errors = [];
    this.warnings = [];
    this.requirements = {
      envVars: [
        'NODE_ENV',
        'JWT_SECRET',
        'SESSION_SECRET',
        'DATABASE_URL',
        'REDIS_URL'
      ],
      optionalEnvVars: [
        'FRONTEND_URL',
        'API_URL',
        'SMTP_HOST',
        'SMTP_USER',
        'SMTP_PASS'
      ]
    };
  }

  async validateProduction() {
    console.log('🔍 Validating production environment...\n');

    this.validateEnvironmentVariables();
    this.validateNodeEnvironment();
    await this.validateDatabaseConnection();
    await this.validateRedisConnection();
    this.validateSecrets();
    this.validateSSLConfiguration();
    this.validateStaticAssets();
    this.validateLogConfiguration();
    this.validateMemoryLimits();

    this.generateReport();
    
    return {
      passed: this.errors.length === 0,
      errors: this.errors,
      warnings: this.warnings
    };
  }

  validateEnvironmentVariables() {
    console.log('📋 Checking environment variables...');
    
    // Check required variables
    for (const envVar of this.requirements.envVars) {
      if (!process.env[envVar]) {
        this.errors.push(`Missing required environment variable: ${envVar}`);
      } else {
        console.log(`✓ ${envVar} is set`);
      }
    }

    // Check optional variables
    for (const envVar of this.requirements.optionalEnvVars) {
      if (!process.env[envVar]) {
        this.warnings.push(`Optional environment variable not set: ${envVar}`);
      } else {
        console.log(`✓ ${envVar} is set`);
      }
    }

    // Check for default/example values
    const dangerousDefaults = {
      JWT_SECRET: ['your-secret-key', 'change-me', 'secret'],
      SESSION_SECRET: ['your-session-secret', 'change-me', 'secret'],
      DATABASE_URL: ['postgres://localhost/myapp']
    };

    for (const [envVar, defaults] of Object.entries(dangerousDefaults)) {
      if (process.env[envVar] && defaults.includes(process.env[envVar])) {
        this.errors.push(`${envVar} is using a default/example value - change it immediately!`);
      }
    }
  }

  validateNodeEnvironment() {
    console.log('\n🔧 Checking Node.js environment...');
    
    if (process.env.NODE_ENV !== 'production') {
      this.warnings.push('NODE_ENV is not set to "production"');
    } else {
      console.log('✓ NODE_ENV is set to production');
    }

    // Check Node.js version
    const nodeVersion = process.version;
    const majorVersion = parseInt(nodeVersion.substring(1).split('.')[0]);
    
    if (majorVersion < 18) {
      this.warnings.push(`Node.js version ${nodeVersion} is below recommended v18+`);
    } else {
      console.log(`✓ Node.js version ${nodeVersion} is supported`);
    }

    // Check for development dependencies
    try {
      const packageJson = require('../../../package.json');
      if (packageJson.devDependencies) {
        this.warnings.push('Development dependencies detected - ensure they are not installed in production');
      }
    } catch (error) {
      this.warnings.push('Could not read package.json to check dependencies');
    }
  }

  async validateDatabaseConnection() {
    console.log('\n🗄️  Testing database connection...');
    
    try {
      const { Framework } = require('@cursoriper/core');
      const framework = new Framework();
      const db = framework.getDatabase();
      
      await db.query('SELECT 1');
      console.log('✓ Database connection successful');
    } catch (error) {
      this.errors.push(`Database connection failed: ${error.message}`);
    }
  }

  async validateRedisConnection() {
    console.log('\n🔴 Testing Redis connection...');
    
    if (!process.env.REDIS_URL) {
      this.warnings.push('Redis URL not configured - caching and sessions may not work optimally');
      return;
    }

    try {
      const Redis = require('redis');
      const client = Redis.createClient({ url: process.env.REDIS_URL });
      
      await client.connect();
      await client.ping();
      await client.quit();
      
      console.log('✓ Redis connection successful');
    } catch (error) {
      this.errors.push(`Redis connection failed: ${error.message}`);
    }
  }

  validateSecrets() {
    console.log('\n🔐 Validating secrets...');
    
    const secrets = ['JWT_SECRET', 'SESSION_SECRET'];
    
    for (const secret of secrets) {
      const value = process.env[secret];
      if (!value) continue;

      if (value.length < 32) {
        this.warnings.push(`${secret} should be at least 32 characters long`);
      } else {
        console.log(`✓ ${secret} has adequate length`);
      }

      // Check for weak patterns
      if (/^[a-zA-Z0-9]+$/.test(value) && value.length < 64) {
        this.warnings.push(`${secret} appears to be simple - consider using a more complex secret`);
      }
    }
  }

  validateSSLConfiguration() {
    console.log('\n🔒 Checking SSL configuration...');
    
    const fs = require('fs');
    const path = require('path');

    if (process.env.SSL_CERT_PATH) {
      const certPath = process.env.SSL_CERT_PATH;
      if (!fs.existsSync(certPath)) {
        this.errors.push(`SSL certificate file not found: ${certPath}`);
      } else {
        console.log('✓ SSL certificate file exists');
      }
    } else {
      this.warnings.push('SSL_CERT_PATH not configured - HTTPS may not work');
    }

    if (process.env.SSL_KEY_PATH) {
      const keyPath = process.env.SSL_KEY_PATH;
      if (!fs.existsSync(keyPath)) {
        this.errors.push(`SSL private key file not found: ${keyPath}`);
      } else {
        console.log('✓ SSL private key file exists');
      }
    } else {
      this.warnings.push('SSL_KEY_PATH not configured - HTTPS may not work');
    }
  }

  validateStaticAssets() {
    console.log('\n📁 Checking static assets...');
    
    const fs = require('fs');
    const path = require('path');

    const publicDir = path.join(process.cwd(), 'public');
    const distDir = path.join(process.cwd(), 'dist');
    const buildDir = path.join(process.cwd(), 'build');

    let assetsFound = false;

    if (fs.existsSync(publicDir)) {
      console.log('✓ Public directory exists');
      assetsFound = true;
    }

    if (fs.existsSync(distDir)) {
      console.log('✓ Dist directory exists');
      assetsFound = true;
    }

    if (fs.existsSync(buildDir)) {
      console.log('✓ Build directory exists');
      assetsFound = true;
    }

    if (!assetsFound) {
      this.warnings.push('No static asset directories found (public, dist, build)');
    }
  }

  validateLogConfiguration() {
    console.log('\n📝 Checking logging configuration...');
    
    const fs = require('fs');
    const path = require('path');

    const logDir = path.join(process.cwd(), 'logs');
    
    if (!fs.existsSync(logDir)) {
      try {
        fs.mkdirSync(logDir, { recursive: true });
        console.log('✓ Created logs directory');
      } catch (error) {
        this.errors.push(`Cannot create logs directory: ${error.message}`);
      }
    } else {
      console.log('✓ Logs directory exists');
    }

    // Check write permissions
    try {
      const testFile = path.join(logDir, 'test.log');
      fs.writeFileSync(testFile, 'test');
      fs.unlinkSync(testFile);
      console.log('✓ Log directory is writable');
    } catch (error) {
      this.errors.push(`Log directory is not writable: ${error.message}`);
    }
  }

  validateMemoryLimits() {
    console.log('\n💾 Checking memory configuration...');
    
    const totalMem = Math.round(process.memoryUsage().rss / 1024 / 1024);
    console.log(`Current memory usage: ${totalMem}MB`);

    // Check V8 heap limit
    const v8 = require('v8');
    const heapStats = v8.getHeapStatistics();
    const heapLimit = Math.round(heapStats.heap_size_limit / 1024 / 1024);
    
    console.log(`V8 heap limit: ${heapLimit}MB`);

    if (heapLimit < 512) {
      this.warnings.push('V8 heap limit is quite low - consider increasing it for production');
    }

    // Check for memory flags
    const execArgs = process.execArgv.join(' ');
    if (execArgs.includes('--max-old-space-size')) {
      console.log('✓ Custom heap size configured');
    } else {
      this.warnings.push('Consider setting --max-old-space-size for production');
    }
  }

  generateReport() {
    console.log('\n' + '='.repeat(60));
    console.log('📊 PRODUCTION VALIDATION REPORT');
    console.log('='.repeat(60));

    if (this.errors.length === 0 && this.warnings.length === 0) {
      console.log('🎉 All checks passed! Your application is ready for production.');
    } else {
      if (this.errors.length > 0) {
        console.log('\n❌ ERRORS (must be fixed):');
        this.errors.forEach((error, index) => {
          console.log(`${index + 1}. ${error}`);
        });
      }

      if (this.warnings.length > 0) {
        console.log('\n⚠️  WARNINGS (recommended to fix):');
        this.warnings.forEach((warning, index) => {
          console.log(`${index + 1}. ${warning}`);
        });
      }
    }

    console.log('\n' + '='.repeat(60));
  }
}

// Usage
const validator = new ProductionValidator();
validator.validateProduction().then(result => {
  if (!result.passed) {
    console.error('\nProduction validation failed!');
    process.exit(1);
  } else {
    console.log('\nProduction validation passed!');
  }
});

module.exports = ProductionValidator;
```

**Production Deployment Script**
```bash
#!/bin/bash
# deploy-production.sh

set -e # Exit on any error

echo "🚀 Starting production deployment..."

# Configuration
APP_NAME="cursoriper-framework"
APP_USER="app"
APP_DIR="/opt/$APP_NAME"
BACKUP_DIR="/opt/backups"
NODE_VERSION="18"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

log_info() {
    echo -e "${GREEN}[INFO]${NC} $1"
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $1"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1"
}

# Pre-deployment checks
check_prerequisites() {
    log_info "Checking prerequisites..."
    
    # Check if running as root or with sudo
    if [[ $EUID -eq 0 ]]; then
        log_error "Don't run this script as root. Use a dedicated user."
        exit 1
    fi
    
    # Check Node.js version
    if ! command -v node &> /dev/null; then
        log_error "Node.js is not installed"
        exit 1
    fi
    
    NODE_CURRENT=$(node --version | cut -d'v' -f2 | cut -d'.' -f1)
    if [ "$NODE_CURRENT" -lt "$NODE_VERSION" ]; then
        log_error "Node.js version $NODE_CURRENT is below required version $NODE_VERSION"
        exit 1
    fi
    
    log_info "✓ Node.js version check passed"
    
    # Check PM2
    if ! command -v pm2 &> /dev/null; then
        log_warn "PM2 not found, installing..."
        npm install -g pm2
    fi
    
    log_info "✓ PM2 check passed"
    
    # Check environment file
    if [ ! -f "$APP_DIR/.env" ]; then
        log_error "Environment file not found at $APP_DIR/.env"
        exit 1
    fi
    
    log_info "✓ Environment file check passed"
}

# Backup current version
backup_current_version() {
    log_info "Creating backup of current version..."
    
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    BACKUP_PATH="$BACKUP_DIR/backup_$TIMESTAMP"
    
    mkdir -p "$BACKUP_DIR"
    
    if [ -d "$APP_DIR" ]; then
        cp -r "$APP_DIR" "$BACKUP_PATH"
        log_info "✓ Backup created at $BACKUP_PATH"
        
        # Keep only last 5 backups
        cd "$BACKUP_DIR"
        ls -t | tail -n +6 | xargs -r rm -rf
        log_info "✓ Old backups cleaned up"
    else
        log_warn "No existing installation to backup"
    fi
}

# Stop application
stop_application() {
    log_info "Stopping application..."
    
    if pm2 list | grep -q "$APP_NAME"; then
        pm2 stop "$APP_NAME" || log_warn "Failed to stop application gracefully"
        sleep 5
        
        # Force kill if still running
        if pm2 list | grep -q "$APP_NAME" | grep -q "online"; then
            pm2 kill || true
            log_warn "Force killed PM2 processes"
        fi
    else
        log_info "Application not running"
    fi
}

# Deploy new version
deploy_new_version() {
    log_info "Deploying new version..."
    
    # Navigate to app directory
    cd "$APP_DIR"
    
    # Pull latest code (if using git)
    if [ -d ".git" ]; then
        log_info "Pulling latest code from repository..."
        git fetch origin
        git reset --hard origin/main
        log_info "✓ Code updated"
    fi
    
    # Install/update dependencies
    log_info "Installing dependencies..."
    npm ci --only=production
    log_info "✓ Dependencies installed"
    
    # Run database migrations
    log_info "Running database migrations..."
    npm run db:migrate || log_warn "Database migration failed"
    
    # Build application (if needed)
    if [ -f "package.json" ] && grep -q "build" package.json; then
        log_info "Building application..."
        npm run build
        log_info "✓ Application built"
    fi
    
    # Set correct permissions
    log_info "Setting file permissions..."
    find "$APP_DIR" -type f -name "*.js" -exec chmod 644 {} \;
    find "$APP_DIR" -type d -exec chmod 755 {} \;
    chmod +x "$APP_DIR/bin/"* 2>/dev/null || true
    log_info "✓ Permissions set"
}

# Start application
start_application() {
    log_info "Starting application..."
    
    cd "$APP_DIR"
    
    # Load environment variables
    export $(cat .env | grep -v '^#' | xargs)
    
    # Start with PM2
    pm2 start ecosystem.config.js --env production || {
        log_error "Failed to start application"
        rollback_deployment
        exit 1
    }
    
    # Save PM2 configuration
    pm2 save
    
    log_info "✓ Application started"
}

# Health check
health_check() {
    log_info "Performing health check..."
    
    local max_attempts=30
    local attempt=1
    
    while [ $attempt -le $max_attempts ]; do
        if curl -f -s "http://localhost:${PORT:-3000}/health" > /dev/null; then
            log_info "✓ Health check passed"
            return 0
        fi
        
        log_info "Health check attempt $attempt/$max_attempts failed, waiting..."
        sleep 2
        ((attempt++))
    done
    
    log_error "Health check failed after $max_attempts attempts"
    return 1
}

# Rollback deployment
rollback_deployment() {
    log_error "Rolling back deployment..."
    
    # Stop current application
    pm2 stop "$APP_NAME" || true
    
    # Find latest backup
    LATEST_BACKUP=$(ls -t "$BACKUP_DIR" | head -n 1)
    
    if [ -n "$LATEST_BACKUP" ]; then
        log_info "Restoring from backup: $LATEST_BACKUP"
        
        # Remove current deployment
        rm -rf "$APP_DIR"
        
        # Restore backup
        cp -r "$BACKUP_DIR/$LATEST_BACKUP" "$APP_DIR"
        
        # Restart application
        cd "$APP_DIR"
        pm2 start ecosystem.config.js --env production
        
        log_info "✓ Rollback completed"
    else
        log_error "No backup found for rollback"
    fi
}

# Setup log rotation
setup_log_rotation() {
    log_info "Setting up log rotation..."
    
    cat > /tmp/cursoriper-logrotate << EOF
$APP_DIR/logs/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 $APP_USER $APP_USER
    postrotate
        pm2 reloadLogs
    endscript
}
EOF

    sudo mv /tmp/cursoriper-logrotate /etc/logrotate.d/cursoriper
    log_info "✓ Log rotation configured"
}

# Main deployment process
main() {
    log_info "=== Production Deployment Started ==="
    
    check_prerequisites
    backup_current_version
    stop_application
    deploy_new_version
    start_application
    
    if health_check; then
        setup_log_rotation
        log_info "🎉 Deployment completed successfully!"
        
        # Show application status
        pm2 status
        pm2 logs "$APP_NAME" --lines 20
    else
        log_error "💥 Deployment failed health check"
        rollback_deployment
        exit 1
    fi
    
    log_info "=== Deployment Process Completed ==="
}

# Handle script interruption
trap 'log_error "Deployment interrupted"; rollback_deployment; exit 1' INT TERM

# Run main function
main "$@"
```

---

## Load Balancing and Scaling Issues

### High Availability Setup Problems

**Problem**: Application not properly load balanced or scaled

**Symptoms**:
```bash
Single point of failure
Uneven load distribution
Session affinity issues
Health check failures
```

**Solutions**:

**Nginx Load Balancer Configuration**
```nginx
# /etc/nginx/sites-available/cursoriper-framework
upstream cursoriper_backend {
    # Load balancing method
    least_conn;
    
    # Application servers
    server 127.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3001 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3003 max_fails=3 fail_timeout=30s;
    
    # Health checks
    keepalive 32;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=auth:10m rate=5r/s;

# Server block for HTTP (redirect to HTTPS)
server {
    listen 80;
    server_name api.cursoriper.com;
    
    # Redirect all HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

# Main server block for HTTPS
server {
    listen 443 ssl http2;
    server_name api.cursoriper.com;
    
    # SSL Configuration
    ssl_certificate /etc/ssl/certs/cursoriper.crt;
    ssl_certificate_key /etc/ssl/private/cursoriper.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    # Logging
    access_log /var/log/nginx/cursoriper-access.log;
    error_log /var/log/nginx/cursoriper-error.log;
    
    # Client settings
    client_max_body_size 50M;
    client_body_timeout 60s;
    client_header_timeout 60s;
    
    # Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;
    
    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
    
    # API endpoints with rate limiting
    location /api/auth {
        limit_req zone=auth burst=10 nodelay;
        proxy_pass http://cursoriper_backend;
        include /etc/nginx/proxy_params;
    }
    
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://cursoriper_backend;
        include /etc/nginx/proxy_params;
    }
    
    # Static assets with caching
    location /static/ {
        alias /opt/cursoriper-framework/public/;
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Served-By nginx;
    }
    
    # WebSocket support
    location /ws {
        proxy_pass http://cursoriper_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400;
    }
    
    # Default location
    location / {
        proxy_pass http://cursoriper_backend;
        include /etc/nginx/proxy_params;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # Buffering
        proxy_buffering on;
        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
    }
}

# Proxy parameters file: /etc/nginx/proxy_params
proxy_set_header Host $http_host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-NginX-Proxy true;

# Disable buffering for real-time applications
proxy_buffering off;
proxy_redirect off;

# Handle connection close
proxy_set_header Connection "";
```

**PM2 Cluster Configuration**
```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'cursoriper-framework',
    script: './bin/www',
    instances: 'max', // Use all CPU cores
    exec_mode: 'cluster',
    
    // Environment variables
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    
    // Production configuration
    node_args: '--max_old_space_size=2048',
    max_memory_restart: '1G',
    
    // Clustering configuration
    instance_var: 'INSTANCE_ID',
    
    // Graceful reload/restart
    kill_timeout: 5000,
    wait_ready: true,
    listen_timeout: 10000,
    
    // Auto-restart configuration
    autorestart: true,
    max_restarts: 10,
    min_uptime: '10s',
    
    // Logging
    log_file: './logs/combined.log',
    out_file: './logs/out.log',
    error_file: './logs/error.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    
    // Monitoring
    pmx: true,
    
    // Source map support
    source_map_support: true,
    
    // Health monitoring
    health_check_grace_period: 3000
  }],
  
  // Multi-instance configuration for load testing
  deploy: {
    production: {
      user: 'deploy',
      host: ['server1.example.com', 'server2.example.com'],
      ref: 'origin/main',
      repo: 'git@github.com:yourusername/cursoriper-framework.git',
      path: '/opt/cursoriper-framework',
      'post-deploy': 'npm install && npm run build && pm2 reload ecosystem.config.js --env production'
    }
  }
};
```

**Application-Level Load Balancing Configuration**
```javascript
// cluster-manager.js
const cluster = require('cluster');
const os = require('os');

class ClusterManager {
  constructor(options = {}) {
    this.options = {
      workers: options.workers || os.cpus().length,
      respawnLimit: options.respawnLimit || 10,
      respawnWindow: options.respawnWindow || 60000, // 1 minute
      gracefulTimeout: options.gracefulTimeout || 30000, // 30 seconds
      ...options
    };
    
    this.workerRestarts = new Map();
  }

  start() {
    if (cluster.isMaster) {
      this.startMaster();
    } else {
      this.startWorker();
    }
  }

  startMaster() {
    console.log(`Master process ${process.pid} is running`);
    console.log(`Starting ${this.options.workers} workers...`);

    // Fork workers
    for (let i = 0; i < this.options.workers; i++) {
      this.forkWorker();
    }

    // Handle worker events
    cluster.on('exit', (worker, code, signal) => {
      console.log(`Worker ${worker.process.pid} died with code ${code} and signal ${signal}`);
      
      if (!worker.exitedAfterDisconnect) {
        console.log('Starting a new worker...');
        this.handleWorkerRestart(worker);
      }
    });

    cluster.on('listening', (worker, address) => {
      console.log(`Worker ${worker.process.pid} listening on ${address.address}:${address.port}`);
    });

    // Graceful shutdown handling
    process.on('SIGTERM', () => this.gracefulShutdown());
    process.on('SIGINT', () => this.gracefulShutdown());

    // Health monitoring
    this.startHealthMonitoring();
  }

  forkWorker() {
    const worker = cluster.fork();
    
    // Set worker timeout
    const timeout = setTimeout(() => {
      console.warn(`Worker ${worker.process.pid} did not respond within timeout`);
      worker.kill('SIGKILL');
    }, 30000);

    worker.on('listening', () => {
      clearTimeout(timeout);
    });

    return worker;
  }

  handleWorkerRestart(worker) {
    const now = Date.now();
    const workerId = worker.id;
    
    if (!this.workerRestarts.has(workerId)) {
      this.workerRestarts.set(workerId, []);
    }

    const restarts = this.workerRestarts.get(workerId);
    
    // Remove old restart records outside the window
    const windowStart = now - this.options.respawnWindow;
    const recentRestarts = restarts.filter(time => time > windowStart);
    
    recentRestarts.push(now);
    this.workerRestarts.set(workerId, recentRestarts);

    // Check if restart limit exceeded
    if (recentRestarts.length > this.options.respawnLimit) {
      console.error(`Worker ${workerId} restart limit exceeded. Not restarting.`);
      return;
    }

    // Fork new worker
    this.forkWorker();
  }

  startWorker() {
    console.log(`Worker ${process.pid} started`);
    
    // Start the application
    require('./app');

    // Handle graceful shutdown
    process.on('SIGTERM', () => {
      console.log(`Worker ${process.pid} received SIGTERM`);
      this.gracefulWorkerShutdown();
    });

    // Report ready state to master
    if (process.send) {
      process.send('ready');
    }
  }

  startHealthMonitoring() {
    setInterval(() => {
      const workers = Object.values(cluster.workers);
      const aliveWorkers = workers.filter(worker => !worker.isDead());
      
      console.log(`Health check: ${aliveWorkers.length}/${workers.length} workers alive`);
      
      // Restart dead workers
      workers.forEach(worker => {
        if (worker.isDead()) {
          console.log(`Restarting dead worker ${worker.id}`);
          this.handleWorkerRestart(worker);
        }
      });
    }, 30000); // Check every 30 seconds
  }

  async gracefulShutdown() {
    console.log('Master process received shutdown signal');
    console.log('Initiating graceful shutdown...');

    const workers = Object.values(cluster.workers);
    
    // Disconnect all workers
    workers.forEach(worker => {
      if (!worker.isDead()) {
        worker.disconnect();
      }
    });

    // Wait for workers to exit gracefully
    const shutdownPromises = workers.map(worker => {
      return new Promise((resolve) => {
        if (worker.isDead()) {
          resolve();
          return;
        }

        const timeout = setTimeout(() => {
          console.log(`Force killing worker ${worker.process.pid}`);
          worker.kill('SIGKILL');
          resolve();
        }, this.options.gracefulTimeout);

        worker.on('exit', () => {
          clearTimeout(timeout);
          resolve();
        });
      });
    });

    await Promise.all(shutdownPromises);
    console.log('All workers shut down. Exiting master process.');
    process.exit(0);
  }

  async gracefulWorkerShutdown() {
    const server = require('./app').server;
    
    if (server) {
      console.log(`Worker ${process.pid} closing server...`);
      
      server.close(() => {
        console.log(`Worker ${process.pid} server closed`);
        process.exit(0);
      });

      // Force exit after timeout
      setTimeout(() => {
        console.log(`Worker ${process.pid} force exit`);
        process.exit(1);
      }, this.options.gracefulTimeout);
    } else {
      process.exit(0);
    }
  }

  // Zero-downtime reload
  async reload() {
    console.log('Starting zero-downtime reload...');
    
    const workers = Object.values(cluster.workers);
    
    for (const worker of workers) {
      await new Promise((resolve) => {
        console.log(`Reloading worker ${worker.process.pid}`);
        
        // Fork new worker first
        const newWorker = this.forkWorker();
        
        // Wait for new worker to be ready
        newWorker.on('listening', () => {
          // Gracefully shut down old worker
          worker.disconnect();
          
          const timeout = setTimeout(() => {
            worker.kill('SIGKILL');
          }, this.options.gracefulTimeout);
          
          worker.on('exit', () => {
            clearTimeout(timeout);
            console.log(`Worker ${worker.process.pid} replaced`);
            resolve();
          });
        });
      });
      
      // Wait a bit between worker replacements
      await new Promise(resolve => setTimeout(resolve, 2000));
    }
    
    console.log('Zero-downtime reload completed');
  }
}

// Usage
if (require.main === module) {
  const manager = new ClusterManager({
    workers: process.env.WORKERS || os.cpus().length,
    gracefulTimeout: 30000
  });
  
  manager.start();
}

module.exports = ClusterManager;
```

---

## Monitoring and Logging

### Application Monitoring Setup

**Problem**: Lack of visibility into application performance and errors

**Symptoms**:
```bash
No visibility into application health
Unable to detect performance issues
Missing error tracking
No alerting on failures
```

**Solutions**:

**Comprehensive Monitoring Setup**
```javascript
// monitoring-setup.js
const promClient = require('prom-client');
const express = require('express');

class MonitoringSystem {
  constructor(options = {}) {
    this.options = {
      collectDefaultMetrics: true,
      defaultLabels: {
        app: 'cursoriper-framework',
        version: process.env.APP_VERSION || '1.0.0',
        environment: process.env.NODE_ENV || 'development'
      },
      metricsPath: '/metrics',
      healthPath: '/health',
      ...options
    };
    
    this.setupMetrics();
    this.setupHealthChecks();
  }

  setupMetrics() {
    // Clear existing metrics
    promClient.register.clear();
    
    // Set default labels
    promClient.register.setDefaultLabels(this.options.defaultLabels);
    
    // Collect default metrics (CPU, memory, etc.)
    if (this.options.collectDefaultMetrics) {
      promClient.collectDefaultMetrics({
        timeout: 5000,
        gcDurationBuckets: [0.001, 0.01, 0.1, 1, 2, 5]
      });
    }

    // Custom metrics
    this.httpRequestDuration = new promClient.Histogram({
      name: 'http_request_duration_seconds',
      help: 'Duration of HTTP requests in seconds',
      labelNames: ['method', 'route', 'status_code'],
      buckets: [0.1, 0.3, 0.5, 0.7, 1, 3, 5, 7, 10]
    });

    this.httpRequestTotal = new promClient.Counter({
      name: 'http_requests_total',
      help: 'Total number of HTTP requests',
      labelNames: ['method', 'route', 'status_code']
    });

    this.databaseQueryDuration = new promClient.Histogram({
      name: 'database_query_duration_seconds',
      help: 'Duration of database queries in seconds',
      labelNames: ['query_type', 'table'],
      buckets: [0.01, 0.1, 0.5, 1, 2, 5, 10]
    });

    this.databaseConnectionsActive = new promClient.Gauge({
      name: 'database_connections_active',
      help: 'Number of active database connections'
    });

    this.cacheHitRate = new promClient.Gauge({
      name: 'cache_hit_rate',
      help: 'Cache hit rate percentage'
    });

    this.activeUsers = new promClient.Gauge({
      name: 'active_users_total',
      help: 'Number of currently active users'
    });

    this.businessModelsTotal = new promClient.Gauge({
      name: 'business_models_total',
      help: 'Total number of business models'
    });

    this.errorRate = new promClient.Counter({
      name: 'errors_total',
      help: 'Total number of errors',
      labelNames: ['type', 'severity']
    });
  }

  setupHealthChecks() {
    this.healthChecks = new Map();
    
    // Database health check
    this.addHealthCheck('database', async () => {
      try {
        const { Framework } = require('@cursoriper/core');
        const framework = new Framework();
        const db = framework.getDatabase();
        
        await db.query('SELECT 1');
        return { status: 'healthy', response_time: Date.now() };
      } catch (error) {
        return { 
          status: 'unhealthy', 
          error: error.message,
          response_time: Date.now()
        };
      }
    });

    // Redis health check
    this.addHealthCheck('redis', async () => {
      try {
        const Redis = require('redis');
        const client = Redis.createClient({ url: process.env.REDIS_URL });
        
        await client.connect();
        const result = await client.ping();
        await client.quit();
        
        return { 
          status: result === 'PONG' ? 'healthy' : 'unhealthy',
          response_time: Date.now()
        };
      } catch (error) {
        return { 
          status: 'unhealthy', 
          error: error.message,
          response_time: Date.now()
        };
      }
    });

    // External API health check
    this.addHealthCheck('external_apis', async () => {
      try {
        // Check critical external APIs
        const apis = [
          { name: 'auth_service', url: process.env.AUTH_SERVICE_URL },
          { name: 'email_service', url: process.env.EMAIL_SERVICE_URL }
        ].filter(api => api.url);

        const results = await Promise.all(
          apis.map(async (api) => {
            try {
              const response = await fetch(`${api.url}/health`, { timeout: 5000 });
              return {
                name: api.name,
                status: response.ok ? 'healthy' : 'unhealthy',
                response_time: response.headers.get('x-response-time') || 'unknown'
              };
            } catch (error) {
              return {
                name: api.name,
                status: 'unhealthy',
                error: error.message
              };
            }
          })
        );

        const allHealthy = results.every(result => result.status === 'healthy');
        
        return {
          status: allHealthy ? 'healthy' : 'degraded',
          services: results
        };
      } catch (error) {
        return { 
          status: 'unhealthy', 
          error: error.message 
        };
      }
    });
  }

  addHealthCheck(name, checkFunction) {
    this.healthChecks.set(name, checkFunction);
  }

  // Middleware to collect HTTP metrics
  metricsMiddleware() {
    return (req, res, next) => {
      const start = Date.now();
      
      res.on('finish', () => {
        const duration = (Date.now() - start) / 1000;
        const route = req.route ? req.route.path : req.path;
        
        this.httpRequestDuration
          .labels(req.method, route, res.statusCode)
          .observe(duration);
        
        this.httpRequestTotal
          .labels(req.method, route, res.statusCode)
          .inc();
      });
      
      next();
    };
  }

  // Middleware for database query metrics
  databaseMetricsWrapper(queryFunction) {
    return async (query, params = []) => {
      const start = Date.now();
      const queryType = query.trim().split(' ')[0].toUpperCase();
      
      try {
        const result = await queryFunction(query, params);
        
        const duration = (Date.now() - start) / 1000;
        this.databaseQueryDuration
          .labels(queryType, 'unknown')
          .observe(duration);
        
        return result;
      } catch (error) {
        this.errorRate.labels('database', 'error').inc();
        throw error;
      }
    };
  }

  // Update business metrics
  updateBusinessMetrics(metrics) {
    if (metrics.activeUsers !== undefined) {
      this.activeUsers.set(metrics.activeUsers);
    }
    
    if (metrics.businessModelsTotal !== undefined) {
      this.businessModelsTotal.set(metrics.businessModelsTotal);
    }
    
    if (metrics.cacheHitRate !== undefined) {
      this.cacheHitRate.set(metrics.cacheHitRate);
    }
    
    if (metrics.databaseConnections !== undefined) {
      this.databaseConnectionsActive.set(metrics.databaseConnections);
    }
  }

  // Express routes for metrics and health
  getRoutes() {
    const router = express.Router();
    
    // Metrics endpoint
    router.get(this.options.metricsPath, async (req, res) => {
      try {
        res.set('Content-Type', promClient.register.contentType);
        const metrics = await promClient.register.metrics();
        res.end(metrics);
      } catch (error) {
        res.status(500).end(error.message);
      }
    });
    
    // Health endpoint
    router.get(this.options.healthPath, async (req, res) => {
      try {
        const healthResults = {};
        let overallStatus = 'healthy';
        
        for (const [name, checkFunction] of this.healthChecks) {
          try {
            healthResults[name] = await checkFunction();
            
            if (healthResults[name].status !== 'healthy') {
              overallStatus = 'degraded';
            }
          } catch (error) {
            healthResults[name] = {
              status: 'unhealthy',
              error: error.message
            };
            overallStatus = 'unhealthy';
          }
        }
        
        const response = {
          status: overallStatus,
          timestamp: new Date().toISOString(),
          version: this.options.defaultLabels.version,
          environment: this.options.defaultLabels.environment,
          uptime: process.uptime(),
          checks: healthResults
        };
        
        const statusCode = overallStatus === 'healthy' ? 200 : 
                          overallStatus === 'degraded' ? 200 : 503;
        
        res.status(statusCode).json(response);
      } catch (error) {
        res.status(500).json({
          status: 'unhealthy',
          error: error.message,
          timestamp: new Date().toISOString()
        });
      }
    });
    
    return router;
  }

  // Start collecting business metrics
  startBusinessMetricsCollection() {
    setInterval(async () => {
      try {
        // Collect business metrics
        const { Framework } = require('@cursoriper/core');
        const framework = new Framework();
        const bmadService = framework.getService('bmad');
        
        if (bmadService) {
          const [modelsCount] = await framework.getDatabase().query(
            'SELECT COUNT(*) as count FROM bmad_business_models'
          );
          
          const [activeUsersCount] = await framework.getDatabase().query(
            'SELECT COUNT(DISTINCT user_id) as count FROM user_sessions WHERE expires_at > NOW()'
          );
          
          this.updateBusinessMetrics({
            businessModelsTotal: modelsCount.count,
            activeUsers: activeUsersCount.count
          });
        }
      } catch (error) {
        console.error('Error collecting business metrics:', error);
        this.errorRate.labels('metrics_collection', 'error').inc();
      }
    }, 60000); // Every minute
  }
}

module.exports = MonitoringSystem;
```

**Structured Logging Setup**
```javascript
// logger-setup.js
const winston = require('winston');
const DailyRotateFile = require('winston-daily-rotate-file');

class LoggerSetup {
  constructor(options = {}) {
    this.options = {
      level: options.level || process.env.LOG_LEVEL || 'info',
      format: options.format || 'json',
      maxFiles: options.maxFiles || '30d',
      maxSize: options.maxSize || '100m',
      dirname: options.dirname || './logs',
      ...options
    };
    
    this.logger = this.createLogger();
    this.setupErrorHandling();
  }

  createLogger() {
    const formats = [];
    
    // Add timestamp
    formats.push(winston.format.timestamp());
    
    // Add error formatting
    formats.push(winston.format.errors({ stack: true }));
    
    // Add metadata
    formats.push(winston.format.metadata({
      fillWith: ['service', 'version', 'environment']
    }));

    // Development vs Production formatting
    if (process.env.NODE_ENV === 'development') {
      formats.push(
        winston.format.colorize(),
        winston.format.simple()
      );
    } else {
      formats.push(winston.format.json());
    }

    const logger = winston.createLogger({
      level: this.options.level,
      format: winston.format.combine(...formats),
      defaultMeta: {
        service: 'cursoriper-framework',
        version: process.env.APP_VERSION || '1.0.0',
        environment: process.env.NODE_ENV || 'development',
        instance: process.env.INSTANCE_ID || process.pid
      },
      transports: this.createTransports()
    });

    // Add console transport in development
    if (process.env.NODE_ENV !== 'production') {
      logger.add(new winston.transports.Console({
        format: winston.format.combine(
          winston.format.colorize(),
          winston.format.simple()
        )
      }));
    }

    return logger;
  }

  createTransports() {
    const transports = [];

    // Error log file
    transports.push(new DailyRotateFile({
      filename: `${this.options.dirname}/error-%DATE%.log`,
      datePattern: 'YYYY-MM-DD',
      level: 'error',
      maxFiles: this.options.maxFiles,
      maxSize: this.options.maxSize,
      zippedArchive: true
    }));

    // Combined log file
    transports.push(new DailyRotateFile({
      filename: `${this.options.dirname}/combined-%DATE%.log`,
      datePattern: 'YYYY-MM-DD',
      maxFiles: this.options.maxFiles,
      maxSize: this.options.maxSize,
      zippedArchive: true
    }));

    // Application-specific logs
    transports.push(new DailyRotateFile({
      filename: `${this.options.dirname}/app-%DATE%.log`,
      datePattern: 'YYYY-MM-DD',
      level: 'info',
      maxFiles: this.options.maxFiles,
      maxSize: this.options.maxSize,
      zippedArchive: true,
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.json()
      )
    }));

    // Audit log for security events
    transports.push(new DailyRotateFile({
      filename: `${this.options.dirname}/audit-%DATE%.log`,
      datePattern: 'YYYY-MM-DD',
      maxFiles: '90d', // Keep audit logs longer
      maxSize: this.options.maxSize,
      zippedArchive: true
    }));

    return transports;
  }

  setupErrorHandling() {
    // Handle uncaught exceptions
    process.on('uncaughtException', (error) => {
      this.logger.error('Uncaught Exception', {
        error: error.message,
        stack: error.stack,
        type: 'uncaught_exception'
      });
      
      // Give time for log to be written
      setTimeout(() => {
        process.exit(1);
      }, 1000);
    });

    // Handle unhandled promise rejections
    process.on('unhandledRejection', (reason, promise) => {
      this.logger.error('Unhandled Promise Rejection', {
        reason: reason instanceof Error ? reason.message : reason,
        stack: reason instanceof Error ? reason.stack : undefined,
        promise: promise.toString(),
        type: 'unhandled_rejection'
      });
    });

    // Handle warnings
    process.on('warning', (warning) => {
      this.logger.warn('Process Warning', {
        name: warning.name,
        message: warning.message,
        stack: warning.stack,
        type: 'process_warning'
      });
    });
  }

  // Express middleware for request logging
  requestLoggingMiddleware() {
    return (req, res, next) => {
      const start = Date.now();
      const originalEnd = res.end;
      
      res.end = function(...args) {
        const duration = Date.now() - start;
        
        // Log request completion
        this.logger.info('HTTP Request', {
          method: req.method,
          url: req.url,
          status: res.statusCode,
          duration,
          userAgent: req.get('User-Agent'),
          ip: req.ip,
          userId: req.user?.id,
          requestId: req.id
        });

        // Log errors
        if (res.statusCode >= 400) {
          this.logger.error('HTTP Error', {
            method: req.method,
            url: req.url,
            status: res.statusCode,
            duration,
            userAgent: req.get('User-Agent'),
            ip: req.ip,
            userId: req.user?.id,
            requestId: req.id
          });
        }
        
        originalEnd.apply(res, args);
      }.bind(this);
      
      next();
    }.bind(this);
  }

  // Security audit logging
  auditLog(event, details = {}) {
    const auditTransport = this.logger.transports.find(
      t => t.filename && t.filename.includes('audit')
    );
    
    if (auditTransport) {
      const auditLogger = winston.createLogger({
        transports: [auditTransport],
        format: winston.format.combine(
          winston.format.timestamp(),
          winston.format.json()
        )
      });
      
      auditLogger.info('Security Event', {
        event,
        ...details,
        timestamp: new Date().toISOString()
      });
    }
  }

  // Business event logging
  businessLog(event, details = {}) {
    this.logger.info('Business Event', {
      event,
      ...details,
      category: 'business',
      timestamp: new Date().toISOString()
    });
  }

  // Performance logging
  performanceLog(operation, duration, details = {}) {
    this.logger.info('Performance Metric', {
      operation,
      duration,
      ...details,
      category: 'performance',
      timestamp: new Date().toISOString()
    });
  }

  getLogger() {
    return this.logger;
  }
}

// Usage
const loggerSetup = new LoggerSetup({
  level: process.env.LOG_LEVEL || 'info',
  dirname: './logs'
});

const logger = loggerSetup.getLogger();

// Export for use throughout application
module.exports = {
  logger,
  loggerSetup,
  auditLog: loggerSetup.auditLog.bind(loggerSetup),
  businessLog: loggerSetup.businessLog.bind(loggerSetup),
  performanceLog: loggerSetup.performanceLog.bind(loggerSetup)
};
```

---

## Backup and Recovery Procedures

### Automated Backup System

**Problem**: No reliable backup and recovery system in place

**Symptoms**:
```bash
No automated backups
Manual backup processes
No tested recovery procedures
Data loss during incidents
```

**Solutions**:

**Comprehensive Backup Strategy**
```bash
#!/bin/bash
# backup-system.sh

set -e

# Configuration
BACKUP_ROOT="/opt/backups"
APP_DIR="/opt/cursoriper-framework"
DB_NAME="cursoriper_production"
RETENTION_DAYS=30
S3_BUCKET="cursoriper-backups"
ENCRYPTION_KEY_FILE="/etc/backup-encryption-key"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

log_info() {
    echo -e "${GREEN}[INFO]${NC} $(date '+%Y-%m-%d %H:%M:%S') - $1"
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $(date '+%Y-%m-%d %H:%M:%S') - $1"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $(date '+%Y-%m-%d %H:%M:%S') - $1"
}

# Create backup directory structure
setup_backup_directories() {
    local timestamp=$(date +%Y%m%d_%H%M%S)
    export BACKUP_DIR="$BACKUP_ROOT/$timestamp"
    
    mkdir -p "$BACKUP_DIR"/{database,files,config,logs}
    
    log_info "Created backup directory: $BACKUP_DIR"
}

# Database backup
backup_database() {
    log_info "Starting database backup..."
    
    local db_backup_file="$BACKUP_DIR/database/postgresql_backup.sql"
    local db_compressed_file="$BACKUP_DIR/database/postgresql_backup.sql.gz"
    
    # PostgreSQL backup
    if command -v pg_dump &> /dev/null; then
        PGPASSWORD="$DB_PASSWORD" pg_dump \
            -h "$DB_HOST" \
            -U "$DB_USER" \
            -d "$DB_NAME" \
            --verbose \
            --no-owner \
            --no-privileges \
            --create \
            --clean \
            > "$db_backup_file"
        
        # Compress backup
        gzip "$db_backup_file"
        
        log_info "✓ PostgreSQL database backup completed"
    else
        log_error "pg_dump not found - skipping database backup"
        return 1
    fi
    
    # Redis backup (if applicable)
    if [ -n "$REDIS_URL" ]; then
        redis-cli --rdb "$BACKUP_DIR/database/redis_backup.rdb" || log_warn "Redis backup failed"
    fi
    
    # Verify backup integrity
    if [ -f "$db_compressed_file" ]; then
        if gzip -t "$db_compressed_file"; then
            log_info "✓ Database backup integrity verified"
        else
            log_error "Database backup is corrupted"
            return 1
        fi
    fi
}

# Application files backup
backup_application_files() {
    log_info "Starting application files backup..."
    
    local files_backup="$BACKUP_DIR/files/application_files.tar.gz"
    
    # Create list of directories to backup
    local backup_paths=(
        "$APP_DIR/config"
        "$APP_DIR/uploads"
        "$APP_DIR/storage"
        "$APP_DIR/certs"
        "$APP_DIR/.env"
    )
    
    # Filter existing paths
    local existing_paths=()
    for path in "${backup_paths[@]}"; do
        if [ -e "$path" ]; then
            existing_paths+=("$path")
        fi
    done
    
    if [ ${#existing_paths[@]} -gt 0 ]; then
        tar -czf "$files_backup" "${existing_paths[@]}" 2>/dev/null || {
            log_error "Failed to create application files backup"
            return 1
        }
        
        log_info "✓ Application files backup completed"
    else
        log_warn "No application files found to backup"
    fi
}

# Configuration backup
backup_configuration() {
    log_info "Starting configuration backup..."
    
    local config_backup="$BACKUP_DIR/config"
    
    # System configuration
    if [ -d "/etc/nginx/sites-available" ]; then
        cp -r /etc/nginx/sites-available "$config_backup/nginx-sites" || true
    fi
    
    if [ -d "/etc/ssl/certs" ]; then
        find /etc/ssl/certs -name "*cursoriper*" -exec cp {} "$config_backup/" \; 2>/dev/null || true
    fi
    
    # PM2 configuration
    if command -v pm2 &> /dev/null; then
        pm2 save --force
        cp ~/.pm2/dump.pm2 "$config_backup/pm2_dump.pm2" 2>/dev/null || true
    fi
    
    # Environment variables (sanitized)
    if [ -f "$APP_DIR/.env" ]; then
        # Remove sensitive values, keep structure
        sed 's/=.*/=***REDACTED***/' "$APP_DIR/.env" > "$config_backup/env_template"
    fi
    
    log_info "✓ Configuration backup completed"
}

# Log files backup
backup_logs() {
    log_info "Starting log files backup..."
    
    local logs_backup="$BACKUP_DIR/logs/application_logs.tar.gz"
    local log_dirs=(
        "$APP_DIR/logs"
        "/var/log/nginx"
        "/var/log/postgresql"
    )
    
    local existing_log_dirs=()
    for dir in "${log_dirs[@]}"; do
        if [ -d "$dir" ]; then
            existing_log_dirs+=("$dir")
        fi
    done
    
    if [ ${#existing_log_dirs[@]} -gt 0 ]; then
        # Only backup recent logs (last 7 days)
        find "${existing_log_dirs[@]}" -name "*.log" -mtime -7 -type f | \
        tar -czf "$logs_backup" -T - 2>/dev/null || {
            log_warn "Failed to backup some log files"
        }
        
        log_info "✓ Log files backup completed"
    else
        log_warn "No log directories found to backup"
    fi
}

# Encrypt backup
encrypt_backup() {
    log_info "Encrypting backup..."
    
    if [ ! -f "$ENCRYPTION_KEY_FILE" ]; then
        log_warn "Encryption key not found - skipping encryption"
        return 0
    fi
    
    local encrypted_backup="$BACKUP_DIR.tar.gz.enc"
    
    # Create compressed archive
    tar -czf "$BACKUP_DIR.tar.gz" -C "$BACKUP_ROOT" "$(basename "$BACKUP_DIR")"
    
    # Encrypt the archive
    openssl enc -aes-256-cbc -salt -in "$BACKUP_DIR.tar.gz" -out "$encrypted_backup" -pass file:"$ENCRYPTION_KEY_FILE"
    
    if [ -f "$encrypted_backup" ]; then
        # Remove unencrypted files
        rm -rf "$BACKUP_DIR" "$BACKUP_DIR.tar.gz"
        export BACKUP_FILE="$encrypted_backup"
        log_info "✓ Backup encrypted successfully"
    else
        log_error "Backup encryption failed"
        return 1
    fi
}

# Upload to cloud storage
upload_to_cloud() {
    log_info "Uploading backup to cloud storage..."
    
    local backup_file="${BACKUP_FILE:-$BACKUP_DIR.tar.gz}"
    
    if [ ! -f "$backup_file" ]; then
        log_error "Backup file not found: $backup_file"
        return 1
    fi
    
    # Upload to S3 (requires AWS CLI configured)
    if command -v aws &> /dev/null; then
        local s3_key="backups/$(date +%Y/%m/%d)/$(basename "$backup_file")"
        
        aws s3 cp "$backup_file" "s3://$S3_BUCKET/$s3_key" \
            --storage-class STANDARD_IA \
            --metadata "timestamp=$(date -u +%Y-%m-%dT%H:%M:%SZ),environment=$NODE_ENV" || {
            log_error "Failed to upload backup to S3"
            return 1
        }
        
        log_info "✓ Backup uploaded to S3: s3://$S3_BUCKET/$s3_key"
    else
        log_warn "AWS CLI not found - skipping cloud upload"
    fi
}

# Cleanup old backups
cleanup_old_backups() {
    log_info "Cleaning up old backups..."
    
    # Local cleanup
    find "$BACKUP_ROOT" -name "*.tar.gz*" -mtime +$RETENTION_DAYS -delete 2>/dev/null || true
    find "$BACKUP_ROOT" -type d -empty -delete 2>/dev/null || true
    
    # S3 cleanup (if AWS CLI available)
    if command -v aws &> /dev/null; then
        local cutoff_date=$(date -d "$RETENTION_DAYS days ago" +%Y-%m-%d)
        
        aws s3api list-objects-v2 \
            --bucket "$S3_BUCKET" \
            --prefix "backups/" \
            --query "Contents[?LastModified<='${cutoff_date}T23:59:59.000Z'].Key" \
            --output text | \
        xargs -r -n1 aws s3 rm "s3://$S3_BUCKET/" || log_warn "S3 cleanup failed"
    fi
    
    log_info "✓ Old backups cleaned up"
}

# Verify backup integrity
verify_backup() {
    log_info "Verifying backup integrity..."
    
    local backup_file="${BACKUP_FILE:-$BACKUP_DIR.tar.gz}"
    
    if [ ! -f "$backup_file" ]; then
        log_error "Backup file not found for verification"
        return 1
    fi
    
    # Test archive integrity
    if [[ "$backup_file" == *.tar.gz ]]; then
        if tar -tzf "$backup_file" >/dev/null 2>&1; then
            log_info "✓ Backup archive integrity verified"
        else
            log_error "Backup archive is corrupted"
            return 1
        fi
    elif [[ "$backup_file" == *.enc ]]; then
        # For encrypted files, just check if file is readable
        if [ -r "$backup_file" ] && [ -s "$backup_file" ]; then
            log_info "✓ Encrypted backup file verified"
        else
            log_error "Encrypted backup file is corrupted or empty"
            return 1
        fi
    fi
}

# Send notification
send_notification() {
    local status="$1"
    local message="$2"
    
    # Email notification (if configured)
    if [ -n "$NOTIFICATION_EMAIL" ] && command -v mail &> /dev/null; then
        echo "$message" | mail -s "Backup $status - CursorRIPER Framework" "$NOTIFICATION_EMAIL"
    fi
    
    # Slack notification (if webhook configured)
    if [ -n "$SLACK_WEBHOOK_URL" ]; then
        local color="good"
        [ "$status" != "SUCCESS" ] && color="danger"
        
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"attachments\":[{\"color\":\"$color\",\"text\":\"$message\"}]}" \
            "$SLACK_WEBHOOK_URL" >/dev/null 2>&1 || true
    fi
}

# Main backup function
main() {
    local start_time=$(date +%s)
    log_info "=== Starting backup process ==="
    
    # Load environment variables
    if [ -f "$APP_DIR/.env" ]; then
        set -a
        source "$APP_DIR/.env"
        set +a
    fi
    
    # Setup
    setup_backup_directories
    
    # Perform backups
    local failed_steps=()
    
    backup_database || failed_steps+=("database")
    backup_application_files || failed_steps+=("files")
    backup_configuration || failed_steps+=("configuration")
    backup_logs || failed_steps+=("logs")
    
    # Post-processing
    if [ ${#failed_steps[@]} -eq 0 ]; then
        encrypt_backup || failed_steps+=("encryption")
        verify_backup || failed_steps+=("verification")
        upload_to_cloud || failed_steps+=("upload")
    fi
    
    cleanup_old_backups
    
    # Summary
    local end_time=$(date +%s)
    local duration=$((end_time - start_time))
    
    if [ ${#failed_steps[@]} -eq 0 ]; then
        local message="Backup completed successfully in ${duration}s"
        log_info "✓ $message"
        send_notification "SUCCESS" "$message"
    else
        local message="Backup completed with failures: ${failed_steps[*]} (${duration}s)"
        log_error "$message"
        send_notification "FAILURE" "$message"
        exit 1
    fi
    
    log_info "=== Backup process completed ==="
}

# Recovery function
restore_from_backup() {
    local backup_file="$1"
    
    if [ -z "$backup_file" ]; then
        log_error "Usage: $0 restore <backup_file>"
        exit 1
    fi
    
    log_info "=== Starting restore process ==="
    log_info "Restoring from: $backup_file"
    
    # Stop application
    pm2 stop all || true
    
    # Create restore point
    local restore_point="/tmp/restore_point_$(date +%Y%m%d_%H%M%S)"
    mkdir -p "$restore_point"
    
    # Backup current state
    [ -d "$APP_DIR" ] && cp -r "$APP_DIR" "$restore_point/" || true
    
    # Extract backup
    if [[ "$backup_file" == *.enc ]]; then
        # Decrypt first
        local decrypted_file="${backup_file%.enc}"
        openssl enc -aes-256-cbc -d -in "$backup_file" -out "$decrypted_file" -pass file:"$ENCRYPTION_KEY_FILE"
        backup_file="$decrypted_file"
    fi
    
    # Extract archive
    tar -xzf "$backup_file" -C /tmp/
    local extracted_dir="/tmp/$(basename "$backup_file" .tar.gz)"
    
    # Restore files
    if [ -d "$extracted_dir/files" ]; then
        log_info "Restoring application files..."
        tar -xzf "$extracted_dir/files/application_files.tar.gz" -C /
    fi
    
    # Restore database
    if [ -f "$extracted_dir/database/postgresql_backup.sql.gz" ]; then
        log_info "Restoring database..."
        gunzip -c "$extracted_dir/database/postgresql_backup.sql.gz" | \
        PGPASSWORD="$DB_PASSWORD" psql -h "$DB_HOST" -U "$DB_USER" -d "$DB_NAME"
    fi
    
    # Restart application
    cd "$APP_DIR"
    pm2 start ecosystem.config.js --env production
    
    log_info "✓ Restore completed"
    log_info "Restore point saved at: $restore_point"
}

# Handle command line arguments
case "${1:-backup}" in
    "backup")
        main
        ;;
    "restore")
        restore_from_backup "$2"
        ;;
    *)
        echo "Usage: $0 {backup|restore <backup_file>}"
        exit 1
        ;;
esac
```

---

*Last Updated: June 28, 2025*  
*Framework Version: CursorRIPER.sigma v1.0+*
