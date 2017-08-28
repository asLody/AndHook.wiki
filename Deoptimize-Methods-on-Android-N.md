``````````
	auto GetMainThreadGroup = Invoke<jobject(art::Runtime::*)()>(base, elf, "_ZNK3art7Runtime18GetMainThreadGroupEv");
	auto maingroup          = (runtime->*GetMainThreadGroup)();
	DEBUG_LOGI("maingroup = %p", maingroup);

	char *ps = reinterpret_cast<char *>(runtime);
	char *pf = ps;
	char *pe = ps + 2048u; // hardcode
	while (pf < pe) {
		if (*reinterpret_cast<jobject *>(pf) == maingroup) {
			DEBUG_LOGI("found group at %p, offset %u", pf, pf - ps);
			break;
		} //if
		++pf;
	}
	if (pf >= pe) {
		LOGE("failed to obtain Instrumentation pointer!");
		return;
	} //if

	auto ins = reinterpret_cast<art::instrumentation::Instrumentation *>(pf - 216u); // hardcode, sizeof Instrumentation
	DEBUG_LOGI("ins at %p", ins);

	if (!*reinterpret_cast<bool *>(pf - 216u + 196u)) { // hardcode, offset of deoptimization_enabled_
		auto EnableDeoptimization = Invoke<void(art::instrumentation::Instrumentation::*)()>(base, elf, "_ZN3art15instrumentation15Instrumentation20EnableDeoptimizationEv");
		(ins->*EnableDeoptimization)();
		DEBUG_LOGI("EnableDeoptimization called");
	} //if

	auto Deoptimize = Invoke<__func_type(art::instrumentation::Instrumentation::Deoptimize)>(fixed_base, elf, "_ZN3art15instrumentation15Instrumentation10DeoptimizeEPNS_9ArtMethodE");
	(ins->*Deoptimize)(static_cast<art::ArtMethod *>(method));
	DEBUG_LOGI("Deoptimized method %p", method);
``````````