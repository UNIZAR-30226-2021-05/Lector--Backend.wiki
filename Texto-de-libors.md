# Offset
Endpoit: http://lectorbrainbook.herokuapp.com/libro/offset/<str:file>/<int:ini_offset>/<int:characters>


Metodo: GET 

Ejemplo request:
```
http://lectorbrainbook.herokuapp.com/libro/offset/LPrueba.pdf/0/500
```

Ejemplo response OK:
```
{
     "text": "\f\fPenetration testing\n\n\f\fPenetration \n\ntesting\n\n a Hands-on introduction   \n\nto Hacking\n\nby Georgia Weidman\n\nSan Francisco\n\n\fPenetration testing. Copyright © 2014 by Georgia Weidman.\n\nAll rights reserved. No part of this work may be reproduced or transmitted in any form or by any means, electronic \nor mechanical, including photocopying, recording, or by any information storage or retrieval system, without the \nprior written permission of the copyright owner and the publisher.\n\nPrinted in",
     "finalOffset": 493,
     "realCharacters": 493
 }
```