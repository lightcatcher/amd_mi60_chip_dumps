flash wrong file from techpowerup.

had a second card of the MI50 ready, dumped the contents of both chips

on arch linux i used flashrom

to save a vbios to file:
flashrom -p ch341a_spi -r dump.bin -c MX25L1605A/MX25L1606E/MX25L1608E

to write a file to vbios
flashrom -p ch341a_spi -w dump.bin -c MX25L1605A/MX25L1606E/MX25L1608E
