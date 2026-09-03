# Video Demonstration — Command Script

Run these in order while screen-recording. Narrate what each command shows and why,
in your own words — don't just read this file aloud. Replace placeholder values
(guest names, IPs, script name) with your actual ones before recording.

---

## Segment 1 — Host and a guest launching (V1)

```bash
# Confirm Dom0 is genuinely running Xen, not plain Linux
sudo xl info
sudo xl list

ip a
# point out xenbr0 and the guest vifs

# Launch/attach to a guest console
sudo xl console bvm
# (Ctrl + ] to detach cleanly when done — don't just close the window)
```
Narrate: what xl info/xl list prove, and what makes this different from a normal Linux host.

---

## Segment 2 — A script running live (V2)
 sudo xl list 

```bash
# Guest-provisioning script (Part C) — replace with your actual script name/path
sudo /usr/local/sbin/auto-provision-guest.sh joanna 


sudo xl console joanna 
# confirm the new guest appears, running, alongside existing guests
```
Narrate: what the script just did (created storage, generated config, started the guest),
and what you'd have had to do manually without it.

---

## Segment 3 — Two-tier application working (V3)

```bash
# Show both guests' addresses
ip a          # run on clone1 (web guest)
ip a          # run on guest1 (db guest)
```

```
# In a browser, on clone1's address:
http://10.118.24.28/
# show the page rendering: "1: Hello from the DB guest"
```

```sql
-- On guest1 (db guest)
sudo mysql
USE appdb;
SELECT * FROM messages;

-- Insert a new row live, on camera
INSERT INTO messages (content) VALUES ('Live demo update');
SELECT * FROM messages;
```

```
# Back in the browser — hard refresh
http://10.118.24.28/
# show the new row now appearing: "2: Live demo update"
```
Narrate: the request path (browser → clone1/Apache/PHP → guest1/MySQL → back),
and point out that the new row appeared without touching Apache or PHP —
proof the data is genuinely live.

---

## Segment 4 — Lifecycle action (V4)

```bash
sudo xl shutdown <guest-name>
sudo xl list
# confirm the guest is gone / no longer listed
```
Narrate: this is a graceful shutdown (compare briefly to xl destroy, which is
an abrupt stop equivalent to pulling power).

---

ALTER USER 'webuser'@'10.118.24.28' IDENTIFIED WITH mysql_native_password BY 'webpass';
FLUSH PRIVILEGES;


