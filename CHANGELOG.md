# Changelog

## [3.0.1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v3.0.0...v3.0.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#194](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/194)) ([a01b5f7](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/a01b5f7fd6a7f8d958d7b568415213ff471319d1))
* **deps:** bump the org-actions group with 7 updates ([#195](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/195)) ([0305853](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0305853f95d6b1adbb2b694568dd9f3129176842))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/375)) ([#190](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/190)) ([2d29403](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2d29403b0b48289d2d4c25deb5e4c0694f5e9a4e))

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v2.0.1...v3.0.0) (2026-10-22)


### ⚠ BREAKING CHANGES

* storage public access defaults to Disabled and Shared Key is off. public_network_access replaces public_network_access_enabled. The vm_diag SAS, its inputs and output are removed. CMK defaults off and core_kv_id is optional. Cloud Shell moves to module.cloudshell_sa.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#188](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/188)) ([4f16848](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4f16848e6903e4655207e5e509820db618edf9a5))

## [2.0.1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v2.0.0...v2.0.1) (2026-10-20)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#184](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/184)) ([dca3b1f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/dca3b1f5dd6275a6934bdeb4ceae0d8858e78748))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v1.1.3...v2.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* require Terraform 1.16 and azurerm 5.7 ([#185](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/185))

### Features

* require Terraform 1.16 and azurerm 5.7 ([#185](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/185)) ([567b094](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/567b094b00014cb7fa44765278df658ca3d6cc69))

## [1.1.3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v1.1.2...v1.1.3) (2026-10-20)


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([8f6fe89](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8f6fe8989e5b5d2a028b363366969aa9ac738b8a))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#159](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/159)) ([c3881d2](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c3881d26d86c072244a5a9deab66a77d1fe78f1e))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#172](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/172)) ([43df4c7](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/43df4c77fcec33ea26e3855851acf29eac7a94ad))
* **deps:** bump the org-actions group with 7 updates ([#167](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/167)) ([f212e15](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f212e159700b0e3be269af214ca4407f7ccd0e43))
* **deps:** bump the org-actions group with 7 updates ([#183](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/183)) ([5ad9a76](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/5ad9a765a53617cb482317a67cb668025906d7a2))
* **deps:** bump the org-actions group with 8 updates ([#161](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/161)) ([265d604](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/265d6043b29b70a79d89426909da8f65fae27ba7))
* **deps:** bump the org-actions group with 8 updates ([#162](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/162)) ([4e1c6ec](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4e1c6ec36c9cc2543d8333f682379491acd74a51))
* **deps:** bump the org-actions group with 8 updates ([#163](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/163)) ([3f3a7e4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3f3a7e4c7d5e11d1d73920c3578fbd607521e073))
* **deps:** bump the org-actions group with 8 updates ([#164](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/164)) ([705e64d](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/705e64d802ab3b60cb21c289be174890ce3e4e83))
* **docs:** generate README from _header.md and _footer.md ([#170](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/170)) ([2ba6ebf](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2ba6ebf2268a556ed08508f04624d8b0e085ec22))
* refresh PR template ([#169](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/169)) ([2d04611](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2d04611b0bbcf06aa381bf386a57171077b655dd))
* retire org-tree-readme ([#165](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/165)) ([d56554f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d56554fc3a9b48197a16169f8d3b6b39ed8a0ba0))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v1.1.1...v1.1.2) (2026-07-06)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide) ([#146](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/146)) ([0cc9c47](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0cc9c47640c23d47bcf73427056efcd751953012))
* tf validate workflow ([b2e6556](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/b2e6556b08fed7f0f8c6100da45aaf72f5efc895))
* tf validate workflow ([f346bee](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f346bee46f68f2162e42dc022d9cc7e4b4be568a))
* update license year to 2026 ([#57](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/57)) ([916745d](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/916745d33710e5cb2f0b3d5118b53b9df1980534))
* use correct CoalForge team slug ([d45b6c5](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d45b6c530a85f08fd375b697c1db627e889c9aa4))


### Miscellaneous

* **ci:** re-pin org workflows to Actions v0.8.1 + dependabot auto-merge ([#147](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/147)) ([d2c00ea](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d2c00eaa0c57ee33f633595bc38c0a4769c44cea))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([4847f04](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4847f044d95bbb5467e310fc5fc206e2035786fc))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([8a281b4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8a281b42c7fef37d3820dedcf5f54e01bbca51b8))
* **deps:** bump actions/github-script from 8 to 9 ([#136](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/136)) ([2bac135](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2bac1358c6c43c4de6cd121045c45ca2967e4baa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([7064387](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/706438792146dd6651cdaf37c2752aa995b65467))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([49f3b8b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/49f3b8b4843f6d2e2b5b4dbf80a15c0100ebb396))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([3fe76e9](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3fe76e93e053865aeb639e95b5c7a8cdeaedf99e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([95406e5](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/95406e54d90940648f372a04ce7312c90c21b507))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([7fc160f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7fc160f2ad14275a566cf591fc908492537a7d5a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([9825a8e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/9825a8e14b8dc2b5e04da57eb9595c737e3d09d4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([5194fe3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/5194fe352451ff9de6db43086d4077e2fac0be13))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([f0f3690](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f0f3690a60d525d60b9feb3d60ebc58b6b19b982))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([dbdc89a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/dbdc89a18109839b71cf1d77697815df0426dfad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.0 to 0.1.1 ([e2bc23a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e2bc23a4337909e2da0bfd20551eeb0d6a467966))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.1 to 0.2.1 ([0133e19](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0133e191a46a413d9b3e7d38daed28e92b726a35))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.4 ([ea02799](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/ea0279963050c14b06461407520898ca69b65de1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.0 ([67efb17](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/67efb17b54cf9d2fcc1ac09746ca92f5cf33cc43))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.0 to 0.3.1 ([39072f9](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/39072f9e3f2046c4b19cdced63e2b48c7beb9f21))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([a0cff4a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/a0cff4a95d8788d5c7327794b81f235e5db2c0d7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.0 ([aee0360](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/aee03605e620302c7c43afb41faa7ef8557f7905))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.0 to 0.4.1 ([bfc3a3a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/bfc3a3a467021b060f63f11a263683435d0bfdca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([3b650f1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3b650f155d50f93f212dc41131fa856556f93dfa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([d5a96d3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d5a96d33c6567a75e2bf7cd2fefa9e664278be43))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([2b0aaba](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2b0aaba9f0ff6704f251e886b3357dbdccd38823))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([1b11426](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/1b114260a760f629091c1c4f0e3f2fd9eab0c803))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([7039a13](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7039a138b5125b13c798768e3364784551d562ce))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e17e130](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e17e130f4fb6e070aedd071b804ec6e356b8db02))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([364dba4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/364dba4fb50fa003c030a5ebbbfe725a191b5101))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([c96b7e0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c96b7e063bac5a780d64a2057a628115f8ee941a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([3abbe0b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3abbe0bb89e6e1325ef57796fdb1dee0648b00fa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#150](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/150)) ([12fc4f0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/12fc4f0284d016d1eee286dc7cef2eb26b5826ef))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.0 to 0.1.1 ([89b805a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/89b805a55b4df69e3386399c71fa0b42167f056f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.1 to 0.2.1 ([85ccf0e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/85ccf0ec169c6473adbb5a42d393c0e406375c04))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.2 ([2cab2bb](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2cab2bb41c003f0b2b074f6950f79ee6ac9e6297))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.2 to 0.2.4 ([bdd4894](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/bdd489495a03bfc9bec592d0c3577ea6b35a379e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.1 ([4360c2d](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4360c2ddbb598a83b118ab8f74f5de339ed1723c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([6b6867f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6b6867f854b7aa5fa04076b30a013c042a032bee))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.1 ([368edc4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/368edc4337b2308692999456298091e45070d0e1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([31d7f00](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/31d7f00aaf7e52496f1b8afacfc2591883516296))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.5.1 to 0.7.0 ([#138](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/138)) ([ee9003f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/ee9003fd01000df60d419a07b39d50e21d5756fa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.8.2 to 0.10.0 ([#154](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/154)) ([838e8bb](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/838e8bbdbda26fcecf367bb31eb7a19bbf63be16))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([3f85e06](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3f85e06fe37c9ffd85e467c65b71adf418b661f9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([bc94672](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/bc94672d4450b72d5c287dec96aae0d9c769261a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([0209710](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/020971029549456a5ee97ce38d1500c0d8ede590))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([7a01c9c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7a01c9cde707f9c1512b17778e9a0ee2b94bd6f4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([e972793](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e9727933082e0c52f693485819fddcc13cc0d5d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([5b2f7e0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/5b2f7e080553ac8d6c705bca292b8f5553f9e3ed))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([34cb88e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/34cb88eb41e824019576f82e87fd06e7cd8a4252))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([22bf24f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/22bf24f85ff215edaf16a931b14b32b2857bdcf8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([8a7d1f1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8a7d1f1273c0e457d5ea4c09a21b4cb546e95d28))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#137](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/137)) ([4f43714](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4f437140e95104de3ef68932df8914ed20b2bd67))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#149](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/149)) ([cddb074](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/cddb0747bf2d7083b7d86b8abcabfa17e8d8fa50))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.0 to 0.1.1 ([527f9cf](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/527f9cfed401bf2e2967d93a219d27e4a22ea596))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([c54fea4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c54fea45211ad367ea7ef16088ac8b7b016d7fb9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.4 ([2e7cb8b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2e7cb8b80943beb557fa9cd490f09fa0c02074dc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.0 ([7bd5882](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7bd5882473a37d4ed011fd50eb584c4e0f273a28))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.0 to 0.3.1 ([bc36677](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/bc3667794d932b62f71dbbde6fd9ad5e127d44f1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([93df474](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/93df474f50556f635e210a97d8330c1c51a49c61))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.0 ([9963191](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/996319194714590e89e39c4e82ab9a15da89d21d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.0 to 0.4.1 ([63af0eb](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/63af0ebcce04459d374f22889bcd1cbd28285458))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([03592df](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/03592df6f08bd031154821e0f73896534fa9d67d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([8758ca5](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8758ca55119c5256b5b84d6c094a81dfd871c4f0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([c5ee9e4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c5ee9e4e285905a8fcb9442b7f93bfb0401aaa2b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([2e37a53](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2e37a53f23740e367b020c03141dc6798ae7d5d7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([22a173d](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/22a173d636ae35aae713fcc31b413e2aa6c0661a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([ab51df3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/ab51df3be2aac3c7ff5d1f2275f025bd16ff6193))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([6df6b06](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6df6b061e11f25cf0acce1cfb5e0fb457908bf5f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([14b5731](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/14b57319956c86ca77e8b16ce42a5c5f481f4e03))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#140](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/140)) ([fa00716](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/fa007164943bfd228e99d3be5087fa088a3a0f54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#151](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/151)) ([fdeaa71](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/fdeaa7129bc5f7e553f87aa7b3218a2f674d5403))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#61](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/61)) ([1064c4b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/1064c4b16dcc397d57c29844d4a0d3982bd9bff1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.2 ([64d2c1e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/64d2c1eabe76fd1a1772654474a8ec022c884d64))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.2 to 0.2.4 ([c846de5](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c846de5db008292da137d5f7764083078540e506))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.1 ([ef8ba1c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/ef8ba1c9f815a94360120476082040f83b5deeb1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([016821f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/016821f5e2219165db70f88a53c4515fbbdce183))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.0 ([f45df32](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f45df32eb2114b5e91929de67465475d0a459a51))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.0 to 0.4.1 ([6132cee](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6132ceee87beab8692ba670ac994dda4292d1992))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([3f6b983](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3f6b9830f5940daf6dc5409dd9974d9492f40880))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([f5c9a67](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f5c9a679fd174390a603ce6666d74274a3a010ba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([526d6d9](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/526d6d946d161a065cbc4dc83eb55574319481bc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([67fadc6](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/67fadc64bffc1616dfd06287453b9da2e27ab089))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([9fc828c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/9fc828cd9d62f1bda6dad12c6cadeed2b84871c9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([fa0d391](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/fa0d391169deb15a437b984de4da61b9b8096878))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([23d0c50](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/23d0c504ef4b1f2058917beea774736b9224dd7d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([667fc98](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/667fc982f1415131629e050767074e5d506b3d08))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([20bdfe7](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/20bdfe76795e2c851664674e6dc2ab4f685715d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([d2a4786](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d2a478607ccae5350994449a72b38b0d100f03f9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#152](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/152)) ([29b8e05](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/29b8e05dd04b0ea14d3823b3f5f3d77a4275bf09))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.0 to 0.1.1 ([1b28379](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/1b2837949525241ec1aee13c43dcf8ebda8725fd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([42675cf](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/42675cf6f170ebb99272d233ef9ff903380669a5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.4 ([7f1376c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7f1376cfaa57eef873d2d780b7001c8a4491d253))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.0 ([4939116](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/49391169966ec6ac54722a876c7ec613bbd1d4a0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.0 to 0.3.1 ([672dcdd](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/672dcdd9fdd964bee160da92cc2f494f06fe9776))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([9891644](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/98916448efbf33115453a0c79a7db2b26231aad7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.0 ([86ac727](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/86ac72762fee699fe243988cb3003f531219ba66))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.0 to 0.4.1 ([61432c0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/61432c0c0a72b2c690ad8a5558f2525a13f106ba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([92e2012](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/92e2012850ba2ef3d28263939f3e75fc0c337749))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([968a5a2](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/968a5a2118c7a722da15f931f263b02ed7d73b66))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([7fc8736](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7fc87363bc005f3808a0580fb6fe5025aaf31469))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([050316b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/050316b9b90089653b17d23796a7800944d52aa0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([e256d76](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e256d7667e2bdf1ba2f038d64010ddad6c3f1cb5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([7118c6b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7118c6bc18f2068212218b39cd63c707b061bf16))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([a9be335](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/a9be33512fcd56add6da75d27a01b501eb6e33bb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([dd03a0b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/dd03a0b78d6704a818de08c18f726bd6a0b7c1cb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#139](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/139)) ([1c503db](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/1c503db97b8cf6f7ee415cd89a3a05aea7ad27f4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#148](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/148)) ([27e9a99](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/27e9a99a2b9ab8137b41f19e01059f3d74cd1876))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#60](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/60)) ([90b9a89](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/90b9a89fa13a7a1c6417c290e5d558b442ed74b5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.1 to 0.2.1 ([6909749](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/69097491df7f0d2b26e82608dcf1bdf544c0bb6e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.1 to 0.2.4 ([db48b7c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/db48b7ccadb84dfb7c051143094af761f395733e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.4 to 0.3.0 ([4a84bee](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4a84bee228215ebb68440ecd3e4c4ccb6338ea3a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.0 to 0.3.1 ([4fcf646](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4fcf64663294176f8f1d5243b87744ac0da4ce54))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([f01d080](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f01d0807731d13a4c247c64da188602e3a1ebf4e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.1 ([8155a99](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8155a99991514c70fe2342176ecb33af78cd370a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([40ddc72](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/40ddc720b738b5b9f802030b62e6ed1b5ae350bb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([e87572f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e87572f6c423a71cb64da2b809a54016bf4e980b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([596c915](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/596c91525e5e5b73ca26072e1687f8b350a07cdc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([069a2db](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/069a2db6a00ed2f4b80e20707c532967a5039af7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([06ec9cd](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/06ec9cd514901a020dbbfb99f52e515104f4ad7f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([db73589](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/db73589bea62e64de4155ce04971e9ef7ef4e9a9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([772f153](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/772f1538b163f07f423f6353c06c8a5b65668026))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([4525b0e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4525b0e031d69c5949793759a3e6dd05fb06e74d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([e02f9d7](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e02f9d765df9b14d58091597d48d783403bed548))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([9ae35c1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/9ae35c1ac7e8926e6fb829b4fd32da5145d49f6a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#157](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/157)) ([a3b4e1b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/a3b4e1b2f0c9f1f6e0f9710260cf27cdb66a4e5c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.0 to 0.1.1 ([8c64341](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8c64341186949907b2306e304d95a6556d7188ad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.1 to 0.2.1 ([cb3f65f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/cb3f65ffdbb409878e16c4fbce74b453b554f764))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([be58ef4](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/be58ef4a5bacb0ef63c6cb74b7eb0a0d5476437a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.0 ([f4d701f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f4d701fd871702a30cf654e2adf28886ad4aab84))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.0 to 0.3.1 ([531d804](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/531d804d1cf184c0e3969230337170c855a824e9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([6953339](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6953339a850c12fb4620d0a0a94e0951867b5648))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.0 ([6c56dcc](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6c56dccf1d807051cdf83e8b9c36ded2c45cb88b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.0 to 0.4.1 ([8a60528](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/8a605285fbe5d88986f85e4ecca0fffdebdf17a0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([75fb73c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/75fb73ca348570e3e3173298c74e340da6b45ed3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([fc4e867](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/fc4e867d6439eaed574a1a333a259d1887a3bbd2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([6517540](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6517540d53059e1ef7614ea40cf94c84e9ed64d7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([7311a80](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7311a80fb8ce120a2f6ea1ae80565912f69a46d0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([925475b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/925475b3acd6072a9163d945667489e25a13410d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([121ae52](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/121ae52042475399f5d557d7bd242ae5e1572ac6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([3570da9](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/3570da9fad3834c14b2ec9717cf029016adee46c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([#62](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/62)) ([55be129](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/55be12998d081e936040e5b9169da91b8a39f6f2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.1 to 0.2.1 ([2a30dcd](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2a30dcdd55902d88c9ea8fbba86a25a8d6cbbc07))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.4 ([f3fad81](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f3fad810c340ab6b1d33e7b54474e20b9bb5917e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.1 ([a03417f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/a03417f06e92ecfff40e424d4ef5e1dab41bf1ad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([5885edb](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/5885edb97c5cd1fe0c09ecb3a42cf3be50dc7182))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.1 ([ba09ff2](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/ba09ff2bccb4da83a8c6a125353c1af7bdad2950))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.1 to 0.5.1 ([71ddd8c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/71ddd8c3ba34b9eb9a3aef488a38037df4777df4))
* **deps:** bump the org-actions group with 6 updates ([#158](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/158)) ([f505fcf](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f505fcfa51689f5126ab30f9dcd2ec92989b6b63))
* mass update push by coalforge ([2c5d4df](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/2c5d4df456a07dafcfb93d993a79f181069d5d89))
* remove obsolete update-readme-tree.sh script ([e5e7aa9](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/e5e7aa9ab3a456c04a94398ae38028587a26a000))
* remove obsolete update-readme-tree.sh script ([718bf5c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/718bf5c6dd9a45eb4ca99d0e5f9c11654528fd7d))
* remove old LICENSE file ([7900e03](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/7900e032bf2835831b49090aec89855304dc38cd))
* remove old LICENSE file ([4a7dcbe](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4a7dcbe0e271ebe26024ebcfef688519d2994ffb))
* update CODEOWNERS ([0c680a3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0c680a3bf46c5cdb8f0343808a02bb6f5f50415f))
* update CODEOWNERS ([9a2bd7c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/9a2bd7cd14816612bfeaf884f3ccd0f72f51caab))
* update org-release.yml to v0.2.1 ([#63](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/issues/63)) ([fd17c3a](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/fd17c3a5ed9feca6d7ef2fd32a7623af5395a3e0))
* update PR template ([988356e](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/988356e6776f32699b5230e06772fa6e6cc09582))
* update README tree ([c72fb15](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c72fb154a45af82e9bee5f8a9e5dd5c7e7f6cdbd))
* update README tree ([b6632a3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/b6632a38fec4bca9b74830f6a68b977e9fae7e0a))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v1.1.0...v1.1.1) (2025-11-10)


### Bug Fixes

* storage acct var update ([9fea514](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/9fea51406aedb72d69377818c50691c9f0ca2514))


### Miscellaneous

* update README tree ([6437c09](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/6437c091f08d2f159bf2e433e9b39bcd1e997af1))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/compare/v1.0.8...v1.1.0) (2025-10-15)


### Features

* image gallery configuration for marketplace images ([4bc450f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/4bc450fbdb508571772b46dd87ca9b5b5f7a0bf5))
* initialize dependabot (coalforge) ([cdd8612](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/cdd8612dd7efa691b37b754ac4f3ae7ee37f408d))
* initialize dependabot (coalforge) ([0c4180d](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0c4180d144d8a1fa155122f123187ea466f843e0))
* initialize release-please (coalforge) ([378e733](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/378e733ebfee89dfa5ef913406519bba4d8ef8f1))
* initialize release-please (coalforge) ([d280b32](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d280b320b7a452ade300f3db6ba6cd48fa0cf6ee))


### Bug Fixes

* storage blob cmk ([09c77af](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/09c77afbd2ea6500ab75cb757ba102cf50d4f6ee))


### Miscellaneous

* refresh dependabot.yml & TF sources ([c2c403c](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/c2c403c956be88f92260e75f03d69c880c5c46c6))
* refresh dependabot.yml & TF sources ([d911d3f](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/d911d3f34d7bd1ac89caee1933746f1dd4dfdcaf))
* Sync template files ([f164091](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/f16409150edf47b719a351b2535ece2dab71e4a4))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([bd4a289](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/bd4a2891be298671b82f78acbed137025dcb5880))
* update README tree ([55590d3](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/55590d3821e30c7c7a980fb449d6e8858efa48f4))
* update README tree ([1b2993b](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/1b2993b0b71d00eca6359c8be8c806128274cb06))
* update README tree ([0707678](https://github.com/Coalfire-CF/terraform-azurerm-region-setup/commit/0707678cd53ae69ac7f31b51cc331c5644828a8e))
