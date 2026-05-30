<script setup>
import { computed, reactive, ref } from "vue";
import Alert from "./Alert.vue";

const initialValues = {
	name: "",
	email: "",
	phone: "",
	message: "",
	terms: false,
};

const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const phonePattern = /^[0-9+\s()-]{10,}$/;

function validate(values) {
	const errors = {};
	const phoneDigits = values.phone.replace(/\D/g, "");

	if (values.name.trim().length < 2) {
		errors.name = "Ingresa al menos 2 caracteres.";
	}

	if (!emailPattern.test(values.email.trim())) {
		errors.email = "Ingresa un correo válido.";
	}

	if (!phonePattern.test(values.phone.trim()) || phoneDigits.length < 10) {
		errors.phone = "Ingresa un teléfono válido.";
	}

	if (values.message.trim().length < 10) {
		errors.message = "Cuéntanos un poco más sobre tu proyecto.";
	}

	if (!values.terms) {
		errors.terms = "Debes aceptar el contacto.";
	}

	return errors;
}

const values = reactive({ ...initialValues });
const touched = reactive({});
const submitted = ref(false);
const success = ref(false);

const errors = computed(() => validate(values));

const showError = (field) => (touched[field] || submitted.value) && errors.value[field];

function handleChange(event) {
	const { name, type, value, checked } = event.target;
	values[name] = type === "checkbox" ? checked : value;
}

function handleBlur(event) {
	touched[event.target.name] = true;
}

function resetForm() {
	Object.assign(values, initialValues);
	for (const key of Object.keys(touched)) {
		delete touched[key];
	}
}

function handleSubmit(event) {
	event.preventDefault();
	submitted.value = true;

	if (Object.keys(errors.value).length > 0) {
		return;
	}

	resetForm();
	submitted.value = false;
	success.value = true;
}
</script>

<template>
	<section class="section contact-section" id="contacto" aria-labelledby="contact-title">
		<div class="container contact-grid">
			<div class="contact-copy">
				<p class="eyebrow">Contacto</p>
				<h2 id="contact-title">Cuéntanos qué espacio quieres transformar</h2>
				<p>
					Recibe una primera orientación sobre alcance, tiempos y pasos
					técnicos para iniciar tu proyecto arquitectónico.
				</p>
			</div>

			<form class="contact-form" @submit="handleSubmit" novalidate>
				<div class="field">
					<label for="name">Nombre</label>
					<input
						id="name"
						name="name"
						type="text"
						:value="values.name"
						@blur="handleBlur"
						@input="handleChange"
						:aria-invalid="Boolean(showError('name'))"
						:aria-describedby="showError('name') ? 'name-error' : undefined"
					/>
					<span v-if="showError('name')" class="error" id="name-error">
						{{ errors.name }}
					</span>
				</div>

				<div class="form-row">
					<div class="field">
						<label for="email">Correo</label>
						<input
							id="email"
							name="email"
							type="email"
							:value="values.email"
							@blur="handleBlur"
							@input="handleChange"
							:aria-invalid="Boolean(showError('email'))"
							:aria-describedby="showError('email') ? 'email-error' : undefined"
						/>
						<span v-if="showError('email')" class="error" id="email-error">
							{{ errors.email }}
						</span>
					</div>

					<div class="field">
						<label for="phone">Teléfono</label>
						<input
							id="phone"
							name="phone"
							type="tel"
							:value="values.phone"
							@blur="handleBlur"
							@input="handleChange"
							:aria-invalid="Boolean(showError('phone'))"
							:aria-describedby="showError('phone') ? 'phone-error' : undefined"
						/>
						<span v-if="showError('phone')" class="error" id="phone-error">
							{{ errors.phone }}
						</span>
					</div>
				</div>

				<div class="field">
					<label for="message">Mensaje</label>
					<textarea
						id="message"
						name="message"
						rows="5"
						:value="values.message"
						@blur="handleBlur"
						@input="handleChange"
						:aria-invalid="Boolean(showError('message'))"
						:aria-describedby="showError('message') ? 'message-error' : undefined"
					></textarea>
					<span v-if="showError('message')" class="error" id="message-error">
						{{ errors.message }}
					</span>
				</div>

				<div class="checkbox-field">
					<input
						id="terms"
						name="terms"
						type="checkbox"
						:checked="values.terms"
						@blur="handleBlur"
						@change="handleChange"
						:aria-invalid="Boolean(showError('terms'))"
						:aria-describedby="showError('terms') ? 'terms-error' : undefined"
					/>
					<label for="terms">Acepto que me contacten sobre mi solicitud.</label>
				</div>
				<span v-if="showError('terms')" class="error" id="terms-error">
					{{ errors.terms }}
				</span>

				<button class="button button-primary form-button" type="submit">
					Solicitar asesoría
				</button>

				<Alert
					v-if="success"
					type="success"
					message="Gracias. Tu consulta arquitectónica fue enviada correctamente."
				/>
			</form>
		</div>
	</section>
</template>
