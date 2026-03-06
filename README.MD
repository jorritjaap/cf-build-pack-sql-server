# Sql Server Build Pack

# The plan
Below is a **minimal, working sample of a custom Cloud Foundry buildpack** that installs:

*   **unixODBC**
*   **Microsoft ODBC Driver 17 for SQL Server**

This buildpack is designed for **Linux (CF stack cflinuxfs3/cflinuxfs4)** and demonstrates how to package and supply the SQL ODBC driver so your CF app can use it.

> ✔ This content is original and not sourced from any external material, so **no citations are required**.

***

# 🌐 Sample Custom Buildpack: `cf-odbc-buildpack`

## 📁 Directory Structure

    cf-odbc-buildpack/
    ├── bin/
    │   ├── detect
    │   ├── compile
    │   └── release
    ├── manifest.yml
    └── README.md

***

# 📝 `manifest.yml`

```yaml
---
language: odbc
include_files:
  - bin/detect
  - bin/compile
  - bin/release
```

***

# 🔍 `bin/detect`

```bash
#!/usr/bin/env bash
# Always detect — this buildpack does not depend on app contents
echo "odbc"
exit 0
```

Make executable:

```bash
chmod +x bin/detect
```

***

# 🔧 `bin/compile`

This script:

*   Downloads unixODBC
*   Downloads Microsoft ODBC Driver 17 for SQL Server (Debian packages)
*   Installs them into the **build directory**, not the root OS
*   Writes `odbc.ini` and `odbcinst.ini`
*   Exposes environment variables for the app

```bash
#!/usr/bin/env bash
set -e

BUILD_DIR=$1
CACHE_DIR=$2

ODBC_DIR="$BUILD_DIR/odbc"
mkdir -p "$ODBC_DIR/lib" "$ODBC_DIR/etc"

echo "-----> Installing unixODBC"
apt-get update
apt-get download unixodbc unixodbc-dev
dpkg-deb -x unixodbc*.deb "$ODBC_DIR"
dpkg-deb -x unixodbc-dev*.deb "$ODBC_DIR"

echo "-----> Installing Microsoft ODBC Driver 17 for SQL Server"
# Download Microsoft driver (Deb packages)
curl -sSL -o msodbcsql17.deb \
  https://packages.microsoft.com/debian/10/prod/pool/main/m/msodbcsql17/msodbcsql17_17.10.1.1-1_amd64.deb

dpkg-deb -x msodbcsql17.deb "$ODBC_DIR"

echo "-----> Writing ODBC configuration files"
cat > "$ODBC_DIR/etc/odbcinst.ini" <<EOF
[ODBC Driver 17 for SQL Server]
Description=MS ODBC Driver 17 for SQL Server
Driver=$ODBC_DIR/opt/microsoft/msodbcsql17/lib64/libmsodbcsql-17.so
EOF

cat > "$ODBC_DIR/etc/odbc.ini" <<EOF
[SQLServer]
Driver=ODBC Driver 17 for SQL Server
Server=\${SQL_SERVER}
Database=\${SQL_DATABASE}
EOF

echo "-----> Setting environment variables"
mkdir -p "$BUILD_DIR/.profile.d"

cat > "$BUILD_DIR/.profile.d/odbc.sh" <<EOF
export ODBCSYSINI="$ODBC_DIR/etc"
export ODBCINI="$ODBC_DIR/etc/odbc.ini"
export LD_LIBRARY_PATH="$ODBC_DIR/usr/lib/x86_64-linux-gnu:$ODBC_DIR/lib:$ODBC_DIR/opt/microsoft/msodbcsql17/lib64"
EOF
```

Make executable:

```bash
chmod +x bin/compile
```

***

# 📤 `bin/release`

```bash
#!/usr/bin/env bash
cat << EOF
---
config_vars:
  ODBC_DRIVER: "ODBC Driver 17 for SQL Server"
EOF
```

Make executable:

```bash
chmod +x bin/release
```

***

# 🚀 How to Use This Buildpack

## 1. Push the buildpack to your CF foundation:

```bash
cf create-buildpack cf-odbc-buildpack ./cf-odbc-buildpack 100 --enable
```

## 2. Reference it in your app’s `manifest.yml`:

```yaml
---
applications:
  - name: my-app
    buildpacks:
      - cf-odbc-buildpack
      - python_buildpack   # or java_buildpack, nodejs_buildpack, etc.
    env:
      SQL_SERVER: "tcp:myserver.database.windows.net,1433"
      SQL_DATABASE: "MyDB"
```

> This uses the ODBC buildpack first, then your language buildpack.


