# 💥 Breaking Changes

This document tracks all breaking changes in CursorRIPER.sigma, including migration paths and version-specific compatibility information.

---

## 📋 Overview

**Breaking Change Policy:**
- Breaking changes are **only introduced in major versions** (x.0.0)
- Minor and patch versions (x.y.z) maintain **backward compatibility**
- All breaking changes include **migration guides** and **deprecation warnings**
- **6-month deprecation period** before removal of deprecated features

**Semantic Versioning:**
- **MAJOR** (1.0.0 → 2.0.0): Breaking changes
- **MINOR** (1.0.0 → 1.1.0): New features, backward compatible  
- **PATCH** (1.0.0 → 1.0.1): Bug fixes, backward compatible

---

## 🔄 Current Version Status

### ✅ v1.0.x Series (Current - No Breaking Changes)

**Status:** All v1.0.x releases are fully backward compatible.

**Safe Upgrades:**
- v1.0.0 → v1.0.5: ✅ No breaking changes
- v1.0.1 → v1.0.5: ✅ No breaking changes  
- v1.0.2 → v1.0.5: ✅ No breaking changes
- v1.0.3 → v1.0.5: ✅ No breaking changes
- v1.0.4 → v1.0.5: ✅ No breaking changes

**What This Means:**
- Upgrade any v1.0.x version to v1.0.5 without code changes
- Configuration remains compatible
- API endpoints unchanged
- Database schema compatible
- Plugin interfaces stable

---

## 🚨 Historical Breaking Changes

### 📅 v1.0.0 (Initial Release - January 15, 2025)

**Breaking Changes from CursorRIPER (Original):**

#### 1. **Configuration Format**
**What Changed:** Complete configuration system overhaul
**Impact:** High - Affects all projects

**Before (Original CursorRIPER):**
```javascript
// cursoriper.config.js (verbose format)
module.exports = {
  riperModes: {
    research: {
      enabled: true,
      permissions: {
        read: true,
        write: false,
        execute: false
      },
      tools: {
        webSearch: true,
        fileAccess: true,
        codeExecution: false
      }
    },
    innovation: {
      enabled: true,
      permissions: {
        read: true,
        write: true,
        execute: false
      }
      // ... hundreds of lines of configuration
    }
  }
};
```

**After (CursorRIPER.sigma):**
```javascript
// framework.config.js (symbolic format)
module.exports = {
  riper: {
    modes: 'Ω{r,i,p,e,rev}',
    permissions: 'ℙ{r:Γα,i:Γβ,p:Γγ,e:Γδ,rev:Γε}',
    tools: '@{search,docs,git,fs}'
  }
};
```

**Migration Path:**
```bash
# Use automated migration tool
npx @cursoriper/migrate config ./cursoriper.config.js

# Or manually convert using mapping guide
```

#### 2. **Memory File System**
**What Changed:** Memory file format and naming convention
**Impact:** Medium - Affects projects using memory persistence

**Before:**
```
.cursoriper/
├── memory/
│   ├── project-memory.json
│   ├── user-preferences.json
│   └── session-data.json
```

**After:**
```
data/memory/
├── σ₁.json  # Project context
├── σ₂.json  # User preferences
├── σ₃.json  # Session data
├── σ₄.json  # Module state
├── σ₅.json  # Plugin data
└── σ₆.json  # Custom memory
```

**Migration Path:**
```bash
# Automatic memory file migration
npx @cursoriper/migrate memory ./.cursoriper/memory/
```

#### 3. **Plugin API**
**What Changed:** Plugin registration and lifecycle methods
**Impact:** High - Affects all custom plugins

**Before:**
```javascript
// Original plugin format
function MyPlugin(framework) {
  this.framework = framework;
}

MyPlugin.prototype.initialize = function() {
  // Plugin initialization
};

MyPlugin.prototype.onModeChange = function(newMode) {
  // Handle mode changes
};

module.exports = MyPlugin;
```

**After:**
```javascript
// Sigma plugin format
module.exports = {
  name: 'my-plugin',
  version: '1.0.0',
  
  async initialize(framework) {
    // Plugin initialization with async support
  },
  
  onModeTransition(from, to) {
    // Symbolic mode handling: Ωr → Ωi
  },
  
  async destroy(framework) {
    // Cleanup on plugin unload
  }
};
```

**Migration Path:**
```bash
# Plugin migration utility
npx @cursoriper/migrate plugin ./plugins/my-plugin.js
```

#### 4. **Event System**
**What Changed:** Event naming and payload structure
**Impact:** Medium - Affects event-driven features

**Before:**
```javascript
// Original event system
framework.on('mode-changed', function(data) {
  console.log('Mode changed to:', data.newMode);
});

framework.emit('custom-event', {
  type: 'user-action',
  payload: userData
});
```

**After:**
```javascript
// Sigma event system (symbolic)
framework.events.on('Ω:transition', (from, to) => {
  console.log(`Mode transition: ${from} → ${to}`);
});

framework.events.emit('∂:user', {
  action: 'Γα',
  data: userData
});
```

**Migration Path:**
```javascript
// Event migration helper
const { migrateEvents } = require('@cursoriper/migration-tools');
migrateEvents(framework, oldEventHandlers);
```

#### 5. **CLI Commands**
**What Changed:** Command structure and arguments
**Impact:** Low - Affects automation scripts

**Before:**
```bash
# Original CLI
cursoriper init --mode research --verbose
cursoriper add-context file.js --protection high
cursoriper generate report --format html
```

**After:**
```bash
# Sigma CLI (symbolic)
cursoriper init -m Ωr
cursoriper ctx +file.js -p Ψ₃
cursoriper gen report -f html
```

**Migration Path:**
```bash
# Update shell scripts with new command syntax
# Migration tool provides command mapping
npx @cursoriper/migrate cli ./scripts/
```

---

## 🔮 Planned Breaking Changes

### 📅 v2.0.0 (Planned Q4 2025)

**Major Architecture Overhaul**

#### 1. **TypeScript Migration**
**What Will Change:** Core framework rewritten in TypeScript
**Impact:** Medium - Better type safety, potential syntax changes

**Benefits:**
- Enhanced IDE support and autocomplete
- Better error detection at compile time
- Improved developer experience
- More robust API contracts

**Migration Strategy:**
- JavaScript projects continue to work
- Optional TypeScript definitions provided
- Gradual migration path available
- Breaking changes minimized through compatibility layer

#### 2. **Plugin System v2**
**What Will Change:** Enhanced plugin architecture with better isolation
**Impact:** High - All plugins need updates

**New Features:**
- Plugin sandboxing and security isolation
- Hot-reloading without framework restart
- Plugin dependency management
- Version compatibility checking

**Migration Timeline:**
- **Q2 2025:** Alpha release with migration tools
- **Q3 2025:** Beta release with documentation
- **Q4 2025:** Stable release
- **Q1 2026:** Plugin v1 deprecation

#### 3. **Database Layer v2**
**What Will Change:** New ORM and migration system
**Impact:** Medium - Database schema changes

**Improvements:**
- Better performance and query optimization
- Enhanced relationship management
- Automatic migration generation
- Multi-database transaction support

**Migration Strategy:**
- Automatic schema migration tools
- Backward compatibility mode
- Data preservation guarantees
- Rollback capabilities

### 📅 v3.0.0 (Planned Q2 2026)

**Next-Generation Framework**

#### 1. **Web Assembly Integration**
**What Will Change:** Performance-critical components in WASM
**Impact:** Low - Transparent performance improvements

#### 2. **Microservices Architecture**
**What Will Change:** Optional microservices deployment mode
**Impact:** Medium - New deployment options

#### 3. **AI/ML Integration**
**What Will Change:** Built-in AI assistance for development
**Impact:** Low - Additive features only

---

## 🛡️ Deprecation Warnings

### ⚠️ Currently Deprecated (Remove in v2.0.0)

#### 1. **Legacy Configuration Keys**
**Deprecated in:** v1.0.0
**Removal in:** v2.0.0
**Alternative:** Use symbolic configuration

```javascript
// ⚠️ Deprecated
module.exports = {
  verbose_mode: true,  // Use riper.debug instead
  legacy_plugins: []   // Use plugins.registry instead
};

// ✅ Recommended
module.exports = {
  riper: { debug: true },
  plugins: { registry: [] }
};
```

#### 2. **Old Plugin Lifecycle Methods**
**Deprecated in:** v1.0.0
**Removal in:** v2.0.0
**Alternative:** Use new async lifecycle

```javascript
// ⚠️ Deprecated
MyPlugin.prototype.onLoad = function() { };

// ✅ Recommended  
async initialize(framework) { }
```

### 🔔 Deprecation Schedule

| Feature | Deprecated | Warning Period | Removal |
|---------|------------|---------------|---------|
| Legacy config keys | v1.0.0 | 12 months | v2.0.0 |
| Old plugin lifecycle | v1.0.0 | 12 months | v2.0.0 |
| Verbose CLI commands | v1.0.0 | 12 months | v2.0.0 |
| Legacy event names | v1.0.0 | 12 months | v2.0.0 |

---

## 🧪 Testing Breaking Changes

### 📋 Compatibility Testing

**Before Major Version Upgrade:**

```bash
# 1. Run compatibility checker
npx @cursoriper/compat-check

# 2. Test in isolated environment
npm run test:compatibility

# 3. Check for deprecated features
npx @cursoriper/deprecation-scan

# 4. Generate migration plan
npx @cursoriper/migration-plan
```

**Automated Compatibility Tests:**
```javascript
// compatibility.test.js
describe('Framework Compatibility', () => {
  it('should detect breaking changes', async () => {
    const checker = new CompatibilityChecker();
    const result = await checker.scan('./src');
    
    expect(result.breakingChanges).to.be.empty;
    expect(result.deprecationWarnings).to.have.length.lessThan(5);
  });
  
  it('should validate configuration', () => {
    const config = require('./framework.config.js');
    const validator = new ConfigValidator();
    
    expect(validator.validate(config)).to.be.true;
  });
});
```

### 🔧 Migration Testing Tools

**Configuration Validator:**
```bash
# Validate current configuration against new version
npx @cursoriper/validate-config framework.config.js --target-version=2.0.0

# Output:
# ✅ Core configuration: Compatible
# ⚠️  Plugin configuration: 2 warnings
# ❌ Database configuration: 1 breaking change
```

**Plugin Compatibility Checker:**
```bash
# Check plugin compatibility
npx @cursoriper/validate-plugins ./plugins/ --target-version=2.0.0

# Output:
# ✅ auth-plugin: Compatible
# ⚠️  custom-plugin: Uses deprecated API
# ❌ legacy-plugin: Breaking changes required
```

**API Compatibility Tester:**
```bash
# Test API compatibility
npx @cursoriper/test-api-compat --target-version=2.0.0

# Output:
# ✅ Authentication endpoints: Compatible
# ✅ User management: Compatible  
# ⚠️  File upload: Response format changed
# ❌ Legacy endpoints: Removed in target version
```

---

## 🛠️ Breaking Change Mitigation

### 🔧 Compatibility Layers

**Backward Compatibility Mode:**
```javascript
// Enable compatibility mode for gradual migration
module.exports = {
  compatibility: {
    version: '1.0',
    strictMode: false,
    deprecationWarnings: true,
    autoMigrate: true
  }
};
```

**Feature Flags:**
```javascript
// Use feature flags to test new breaking changes
module.exports = {
  features: {
    useNewPluginSystem: false,    // Test v2 plugin system
    useNewConfigFormat: false,    // Test v2 configuration
    useNewEventSystem: false      // Test v2 events
  }
};
```

### 📦 Migration Utilities

**Automated Migration Tools:**
```bash
# Install migration tools
npm install -g @cursoriper/migration-tools

# Run full project migration
cursoriper-migrate project ./my-project --from=1.0 --to=2.0

# Selective migration
cursoriper-migrate config ./framework.config.js
cursoriper-migrate plugins ./plugins/
cursoriper-migrate events ./src/events/
```

**Step-by-Step Migration:**
```bash
# 1. Analyze current project
cursoriper-migrate analyze

# 2. Generate migration plan
cursoriper-migrate plan --target=2.0.0

# 3. Execute migration steps
cursoriper-migrate execute --step=1  # Config migration
cursoriper-migrate execute --step=2  # Plugin migration
cursoriper-migrate execute --step=3  # Event migration

# 4. Validate migration
cursoriper-migrate validate
```

---

## 📞 Breaking Change Support

### 🆘 Getting Help with Breaking Changes

**Support Channels:**
- **Breaking Changes Support**: breaking-changes@cursoriper.com
- **Migration Assistance**: migration@cursoriper.com
- **Community Help**: [GitHub Discussions](https://github.com/johnpeterman72/CursorRIPER.sigma/discussions)
- **Emergency Support**: emergency@cursoriper.com (for production issues)

**Professional Services:**
- **Migration Consulting**: $200/hour
- **Breaking Changes Assessment**: $500 (fixed price)
- **Full Migration Service**: $2,000+ (depending on project size)
- **Training on New Features**: $100/hour

### 📚 Resources

**Documentation:**
- [Migration Guides](Migration-Guides.md)
- [Version Comparison Chart](#)
- [API Compatibility Matrix](#)
- [Plugin Migration Guide](#)

**Tools:**
- Compatibility checker utility
- Migration automation scripts
- Configuration validators
- Plugin update tools

**Community:**
- Monthly migration webinars
- Community-contributed migration guides
- Peer support in discussions
- Success stories and case studies

---

## 📊 Breaking Change Impact Assessment

### 📈 Impact Levels

**High Impact:** Requires significant code changes
- Plugin API overhauls
- Configuration format changes
- Database schema modifications
- Core framework architecture changes

**Medium Impact:** Requires moderate adjustments
- Event system changes
- CLI command updates
- API response format changes
- Default behavior modifications

**Low Impact:** Minimal changes required
- Parameter renames
- Method signature updates
- Default value changes
- Warning message updates

### 🎯 Risk Mitigation Strategies

**For High Impact Changes:**
- 12-month advance notice
- Alpha/beta testing periods
- Migration automation tools
- Professional migration services
- Compatibility mode support

**For Medium Impact Changes:**
- 6-month advance notice
- Clear migration documentation
- Deprecation warnings
- Community support resources
- Testing utilities

**For Low Impact Changes:**
- 3-month advance notice
- Release notes documentation
- Quick fix guidelines
- Community announcements

---

## 📅 Breaking Change Timeline

### 🗓️ Historical Timeline

| Version | Release Date | Breaking Changes | Migration Effort |
|---------|--------------|-----------------|------------------|
| v1.0.0 | 2025-01-15 | Original → Sigma | High (8-12 hours) |
| v1.0.1 | 2025-02-28 | None | None |
| v1.0.2 | 2025-03-22 | None | None |
| v1.0.3 | 2025-04-10 | None | None |
| v1.0.4 | 2025-05-15 | None | None |
| v1.0.5 | 2025-06-28 | None | None |

### 🔮 Future Timeline

| Version | Planned Date | Expected Breaking Changes | Effort |
|---------|--------------|--------------------------|--------|
| v2.0.0 | Q4 2025 | TypeScript, Plugin v2, DB v2 | High |
| v2.1.0 | Q1 2026 | None (minor release) | None |
| v3.0.0 | Q2 2026 | Microservices, WASM | Medium |

### 📋 Notification Schedule

**12 Months Before:** Major breaking changes announced
**6 Months Before:** Detailed migration guides published
**3 Months Before:** Alpha/beta releases available
**1 Month Before:** Final documentation and tools released
**Release Day:** Stable version with full migration support

---

## ✅ Best Practices for Managing Breaking Changes

### 🔧 For Framework Users

**Stay Updated:**
- Subscribe to release notifications
- Read changelog for each version
- Test new versions in staging environment
- Plan migration windows in advance

**Prepare for Changes:**
- Use feature flags for gradual adoption
- Maintain comprehensive test suites
- Document custom modifications
- Keep backup and rollback plans

**During Migration:**
- Follow official migration guides
- Test thoroughly before production deployment
- Monitor for issues after upgrade
- Seek help early if problems arise

### 🛠️ For Plugin Developers

**Design for Compatibility:**
- Use stable API interfaces
- Avoid deprecated features
- Design modular, loosely-coupled plugins
- Maintain good test coverage

**Stay Informed:**
- Monitor deprecation warnings
- Test against beta releases
- Update plugins proactively
- Communicate with users about updates

---

*Breaking changes are carefully managed to minimize disruption while enabling framework evolution.*

*Last Updated: June 28, 2025*  
*Framework Version: CursorRIPER.sigma v1.0+*

**Questions about breaking changes? Contact our migration team at breaking-changes@cursoriper.com! 🚀**
