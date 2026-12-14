PDF SIGNATURE: PUBLIC KEYS
==========================

(Français plus bas)

The PDFs I sign electronically carry a signature whose certificate is self-signed, so PDF readers show the signer as "unknown". This folder lets you check that the signature really comes from me: compare the certificate fingerprint shown by your PDF reader with the one in FINGERPRINTS.txt.

Files:
- FINGERPRINTS.txt: SHA-256 fingerprints of the certificate and of the public keys.
- ecdsa_p521_cert.pem: certificate of the signature embedded in the PDF (ECDSA P-521, PAdES).
- mldsa87.pub.pem: ML-DSA-87 public key (FIPS 204), for the detached signature "*.mldsa87.sig".
- slhdsa_shake256s.pub.pem: SLH-DSA-SHAKE-256s public key (FIPS 205), for the detached signature "*.slhdsa_shake256s.sig".

The detached signatures and OpenTimestamps proofs (".ots") are not sent with the PDF; I can provide them on request.

Checking them by hand (OpenSSL >= 3.5 for the first two commands):

    openssl pkeyutl -verify -rawin -pubin -inkey mldsa87.pub.pem -in document_signed.pdf -sigfile document_signed.pdf.mldsa87.sig
    openssl pkeyutl -verify -rawin -pubin -inkey slhdsa_shake256s.pub.pem -in document_signed.pdf -sigfile document_signed.pdf.slhdsa_shake256s.sig
    ots verify document_signed.pdf.ots


SIGNATURE DE PDF : CLÉS PUBLIQUES
=================================

Les PDF que je signe électroniquement portent une signature dont le certificat est auto-signé : les lecteurs PDF affichent donc le signataire comme "inconnu". Ce dossier permet de vérifier que la signature vient bien de moi : comparez l'empreinte du certificat affichée par votre lecteur PDF avec celle de FINGERPRINTS.txt.

Fichiers :
- FINGERPRINTS.txt : empreintes SHA-256 du certificat et des clés publiques.
- ecdsa_p521_cert.pem : certificat de la signature intégrée au PDF (ECDSA P-521, PAdES).
- mldsa87.pub.pem : clé publique ML-DSA-87 (FIPS 204), pour la signature détachée "*.mldsa87.sig".
- slhdsa_shake256s.pub.pem : clé publique SLH-DSA-SHAKE-256s (FIPS 205), pour la signature détachée "*.slhdsa_shake256s.sig".

Les signatures détachées et les preuves OpenTimestamps (".ots") ne sont pas envoyées avec le PDF ; je peux les fournir sur demande. Les commandes de vérification sont ci-dessus.
