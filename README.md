# Suricata rule set for the industrial environment

Suricata rule created to detect scan tools targeting PLC interfaces.

The detected tools:
- nmap with the modbus script (https://github.com/nmap/nmap/blob/master/scripts/modbus-discover.nse)
- msfconsole (modbus_banner_grabbing and modbusdetect)
- Zgrab2 https://github.com/zmap/zgrab2
- nmap with bacnet script https://github.com/nmap/nmap/blob/master/scripts/bacnet-info.nse
- Detect Following nuclei tempalte (Pending fork on offical nuclei template)
    - https://github.com/biero-el-corridor/ICS_CPS_nuclei_template?tab=readme-ov-file#plc-model
    - Detect Ethernet/IP CIP requesto for serial number of equipement 
    - Detect S7comm request for serial number of equipement




Suricata is a network IDS, IPS and NSM engine developed by the OISF and the Suricata community :
https://github.com/OISF/suricata
