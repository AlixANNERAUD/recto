# Compared with a CUPS and scanservjs setup

The usual way to share a printer and a scanner in a home network is a CUPS server for printing
and a web front end for scanning, such as [scanservjs](https://github.com/sbs20/scanservjs).
This page compares what it costs to run that setup with what it costs to run recto, with numbers
measured on one machine. It does not rank the features: see
[Is recto for you?](https://github.com/AlixANNERAUD/recto#is-recto-for-you) for that.

Both setups need a CUPS server, so the comparison uses the same CUPS container in both:
`olbat/cupsd`, pinned by the digest that `compose.yml` uses. recto and scanservjs are the two
parts that differ.

## Summary

| | recto 0.1.4 and CUPS | CUPS and scanservjs 3.3.0 |
| --- | --- | --- |
| Containers | 2 | 2 |
| recto or scanservjs image, compressed download | 60.5 MB | 212.1 MB |
| recto or scanservjs image, unpacked on disk | 223 MB | 895 MB |
| CUPS image, compressed download (same in both) | 216.7 MB | 216.7 MB |
| CUPS image, unpacked on disk (same in both) | 948 MB | 948 MB |
| Both images, compressed download | 277.2 MB | 428.8 MB |
| Both images, unpacked on disk | 1171 MB | 1843 MB |
| Time until the web interface answers | 2.4 to 8.7 s (median 4.5 s, 3 runs) | 2.4 to 5.0 s (3 runs) and 21.0 s (1 earlier run, machine under heavy load) |
| Memory 60 s after start, both containers | 21 to 41 MiB (2 to 6 MiB anonymous), 3 runs | 34 to 81 MiB (25 MiB anonymous), 3 runs, and 89 MiB (1 earlier run) |

The times and the memory of the two setups overlap from one run to the next. The clear
difference is the size of the images. A web page for scanning only is as light at idle as recto.
What recto adds is not measured here: it is in the table below.

The sizes of the images are the sizes of the layers of the `linux/arm64` image. The unpacked
size is the one that `docker images` shows.

## What each part does

The table lists what the projects say about themselves in their own README and documentation.
It is not a complete comparison.

| | recto | scanservjs |
| --- | --- | --- |
| Print from a web page | Yes: PDF, JPEG and PNG, on any CUPS printer, without JavaScript | No. Its README describes "a web UI frontend for your scanner". |
| Scan from a web page | Yes: resolution, colors, source, PDF, PNG or JPEG, preview, area, feeder batches in one PDF | Yes: cropping, source, resolution, TIF, JPG, PNG, PDF and text with OCR, filters, multipage scanning |
| Printer and scanner for the operating systems | Yes: IPP Everywhere and AirPrint printer, eSCL scanner | Its README does not mention an eSCL server. The AirSane project does that (not measured). |
| Accounts and sign-in | Local accounts and OpenID Connect | The pages of its documentation on configuration, proxies and Docker do not mention sign-in or accounts |
| Prices, quotas and usage reports | Yes | Not documented |
| Save scans to a folder for Paperless-ngx | **Save to folder** on the scan page | Pipeline automation and file actions, described on its integration page |
| Interface languages | English and French | Many, listed in its README |
| Container privileges | A read-only root file system, no capabilities, user 65532 (`compose.yml`). A USB scanner needs only its device node. | Its Docker page calls `--privileged` the simple way to reach a scanner, says that it gives the container full root access to the host, and recommends sharing the scanner over the network instead. |

## What is not measured

- Memory and CPU while printing or scanning. Every number above is for an idle setup.
- AirSane. It has no official container image, and building it from source was not part of this
  work.
- A real printer or scanner. The setup used the CUPS-PDF virtual printer and the SANE `test`
  backend for both projects.
- `linux/amd64`. All runs were on `linux/arm64`.

## Method and machine

| | |
| --- | --- |
| Date | 2026-12-20 |
| Machine | 8 `aarch64` cores, 9.7 GiB of memory, Debian 13, Linux 6.12 |
| Docker | Engine 29.10.1, with the containerd image store |
| Images | `ghcr.io/alixanneraud/recto:latest` (0.1.4), `sbs20/scanservjs:v3.3.0`, `olbat/cupsd` pinned by digest |
| recto setup | `compose.yml` of the repository with the files of the [first print and scan tutorial](../tutorials/first-print-and-scan.md) that enable SANE's `test` backend, on new volumes |
| scanservjs setup | The same CUPS service, and `sbs20/scanservjs:v3.3.0` with the same SANE `test` backend enabled, without `--privileged` |

The machine was not idle. Other programs ran on it, its load average was between 9 and 16, and
its swap was nearly full. The times are therefore upper bounds. Run the commands below on your
own machine before you rely on these numbers.

How each value was obtained:

- **Compressed size:** the sum of the `size` of the layers in the manifest of the `linux/arm64`
  image, from `docker manifest inspect`.
- **Unpacked size:** the `docker images` column for the image.
- **Time until the web interface answers:** the time between `docker compose up -d` and the first
  answer `200` of a poll every 100 ms to recto's `/health` or to the root page of scanservjs.
  CUPS starts in parallel, so this is not the time until printing works.
- **Memory:** `memory.current` and the `anon` line of `memory.stat` in the control group of each
  container, read from the host 60 s after the first answer, summed over the two containers.
  `memory.current` includes the file pages that the kernel keeps in memory. `anon` is the memory
  that the processes allocated.

## Reproduce

For recto, follow the [first print and scan tutorial](../tutorials/first-print-and-scan.md) up to
step 3, then time and measure:

```sh
docker compose down -v
start=$(date +%s.%N)
docker compose up -d
until curl -fs http://localhost:8080/health >/dev/null; do sleep 0.1; done
awk -v a="$start" -v b="$(date +%s.%N)" 'BEGIN { print "ready after", b - a, "s" }'
sleep 60
for c in $(docker compose ps -q); do
  id=$(docker inspect -f '{{.Id}}' "$c")
  echo "$(docker inspect -f '{{.Name}}' "$c")" \
    "$(cat /sys/fs/cgroup/system.slice/docker-$id.scope/memory.current)" \
    "$(awk '/^anon /{print $2}' /sys/fs/cgroup/system.slice/docker-$id.scope/memory.stat)"
done
```

For the other setup, use a compose file with the `cups` service of `compose.yml` and a second
service `image: sbs20/scanservjs:v3.3.0` that publishes port 8080, and poll
`http://localhost:8080/` instead. The path of the control group is the one of `systemd` with
cgroup version 2. Memory is in bytes.
