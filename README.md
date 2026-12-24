
# Robot PID Controller

Proyek praktikum Version Control System (VCS) dan CI/CD bidang robotika.

## Tujuan
- Implementasi algoritma PID Controller.
- Pengelolaan kode menggunakan Git dan GitHub.
- Penerapan Conventional Commits.
- Pengembangan fitur menggunakan Branch dan Pull Request.
- Pengujian otomatis menggunakan GitHub Actions.
- Implementasi Anti-Windup untuk membatasi integral.

## Menjalankan Program

```bash
python3 src/pid_controller.py
```

## Menjalankan Unit Test

```bash
python3 -m unittest discover -s tests -v
```

## Parameter PID

- Kp: 2.0
- Ki: 0.5
- Kd: 0.1
- Setpoint: 100
- Actual: 80
- dt: 0.1
- Integral Limit: 10.0

## Identitas Praktikan

- Nama: Afiandika Abdullah
- NIM: 4222311007
- Email: afiandikaabdullah646@gmail.com
