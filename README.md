# backup-wordpress-script
bacup de wordpress con escrip de copia todos los dias a las 2 am
NAME="wordpress_db"    
DB_USER="wordpress_user"                              
DB_PASS="wordpressSuperSecurePassword"     
DATE=$(date +"%Y-%m-%d_%H-%M-%S") 
TMP_DIR="$BACKUP_DIR/tmp_$DATE" 

# Crear directorio temporal
mkdir -p "$TMP_DIR"

echo "=== [1] Copiando archivos de WordPress..."
rsync -a --delete "$WP_DIR/" "$TMP_DIR/files/"

echo "=== [2] Copiando base de datos..."
mysqldump -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" > "$TMP_DIR/db_$DATE.sql"

echo "=== [3] Comprimiendo copia de seguridad..."
cd "$BACKUP_DIR"
tar -czf "wordpress_backup_$DATE.tar.gz" "tmp_$DATE"

# Eliminar directorio temporal
rm -rf "$TMP_DIR"

# Mantener solo los últimos 7 backups           
find "$BACKUP_DIR" -type f -name "*.tar.gz" -mtime +7 -exec rm {} \;


#CROTAB

#$sudo crontab -e
#0 2 * * * /usr/local/bin/backup_wordpress.sh >> /var/log/backup_wordpress.log 2>&1

#esto realizará el backup todos los dias a las 2:00 am
