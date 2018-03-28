```country=PH
# allow frontend (e.g., wpa_cli) to be used by all users in 'wheel' group
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=pi
#
# home network; allow all valid ciphers
network={
    ssid="ssid"
    scan_ssid=1
    key_mgmt=WPA-PSK
    psk="password"
}```