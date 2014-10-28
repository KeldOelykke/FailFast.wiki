[StringWithoutSubstringTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutSubstringTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullSubstringFail() {
		String referenceA = null;
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithNullSubstringFail() {
		String referenceA = "";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNullSubstringFail() {
		String referenceA = "okay";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithEmptySubstringFail() {
		String referenceA = null;
		String referenceB = "";
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringEmptyWithEmptySubstringNoFail() {
		String referenceA = "";
		String referenceB = "";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptySubstringFail() {
		String referenceA = "okay";
		String referenceB = "";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingSubstringFailMessage() {
		String referenceA = "okay";
		String referenceB = "xyz";
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB", "addition info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPrefixNoFail() {
		String referenceA = "okay";
		String referenceB = "ka";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingSubstringNoFail() {
		String referenceA = "okay";
		String referenceB = "ka";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfixNoFail() {
		String referenceA = "okay";
		String referenceB = "ay";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfSubstringNoFail() {
		String referenceA = "okay";
		String referenceB = referenceA;
		{
			if(checker.isStringWithoutSubstring(this, referenceA, referenceB))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
