# Credits and notices

The Black Reaper’s Core team built the C# server, gameplay services, local persistence and tests. This December 18, 2026 development edition adds independent player initialization, installation checks and a game server that loads local connection settings separately. The server source is available under [AGPL-3.0-only](LICENSE).

- [BCrypt.Net-Next 4.0.3](https://github.com/BcryptNet/bcrypt.net/blob/4.0.3/licence.txt) hashes the random local password. The MIT notice below applies to this library and System.IO.Hashing.
- [Zinni](https://git.xeondev.com/CovenantOfDayat/zinni) by CovenantOfDayat and contributors, revision `9d3a38f`, provided the Global 3.4 protocol, table and world configuration references. The server uses derived schema, table and level data. Zinni is distributed under the GNU Affero General Public License v3. This release does not run a Zig process.
- [ZenlessData](https://git.mero.moe/dimbreath/ZenlessData) by Dimbreath and contributors provided supplemental table references, including revision `e3945772bb3b498399f898d27d2ac4addbeac3c4`. The project also uses identifiers and values checked against the Global America English reference. These are versioned inputs to the simulation.
- [System.IO.Hashing 10.0.3](https://www.nuget.org/packages/System.IO.Hashing/10.0.3) provides non-cryptographic hashes for world data. See the MIT notice below and [additional notices](NOTICE-Hashing.txt).
- Zenless Zone Zero and its names and trademarks belong to their respective owners. This is an unofficial community project, independent of HoYoverse. The server license covers our software and grants no additional rights to third-party material. No game client, music, art or videos are bundled.

## System.IO.Hashing and BCrypt.Net-Next

The MIT License (MIT)

Copyright (c) .NET Foundation and Contributors

Copyright (c) 2006 Damien Miller djm@mindrot.org (jBCrypt)

Copyright (c) 2013 Ryan D. Emerle (.Net port)

Copyright (c) 2016/2021 Chris McKee (.Net-core port / patches)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
