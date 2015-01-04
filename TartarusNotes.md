# TartarusNotes

Notizen und Links zu dem BackupTool Tartarus. 

/etc/default/tartarus

    BACKUP_MOUNTPOINT="/media/backup1"
    BACKUP_DEVICE="/dev/sdb1"
    SAVE_BACKUP_FOR_DAYS=100

/etc/tartarus.d/etc.conf

    # That's the profile name
    NAME="etc"
    DIRECTORY="/etc"
    
    # We store it to local filesystem (usb-disk)
    # BACKUP_DIR wird in /usr/local/sbin/backup.sh gesetzt
    STORAGE_METHOD="FILE"
    STORAGE_FILE_DIR="$BACKUP_DIR"
    
    COMPRESSION_METHOD="gzip"
    
    # keinen LVM-Snapshot erstellen
    CREATE_LVM_SNAPSHOT="no"
    
    # Tartarus legt Markierungs-Dateien an, um den 
    # genauen Zeitpunkt der letzten Sicherung festzuhalten
    INCREMENTAL_TIMESTAMP_FILE="/var/spool/tartarus/timestamps/etc"

/usr/local/sbin/backup.sh

    #!/bin/sh
    # /usr/local/sbin/tartarus-backup.sh
    # Run all backup profile found in /etc/tartarus/ and pass
    # command line arguments on to tartarus (e.g. -i)
    export BACKUP_DIR=some-dir
    for profile in /etc/tartarus/*.conf; do
      /usr/sbin/tartarus $* "$profile"
    done

Eintrag in crontab

    0 6 * * mon-sat /usr/local/sbin/backup.sh -i 
    0 6 * * sun     /usr/local/sbin/backup.sh