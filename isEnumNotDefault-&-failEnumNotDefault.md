[EnumNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumNotDefaultFailNoMessage() {
		EFoo referenceA = EFoo.VALUE_B;
		try
		{
			if(checker.isEnumNotDefault(this, referenceA))
			{
				failer.failEnumNotDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumNotDefaultFailMessage() {
		EFoo referenceA = EFoo.VALUE_B;
		try
		{
			if(checker.isEnumNotDefault(this, referenceA))
			{
				failer.failEnumNotDefault(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumNullFail() {
		EFoo referenceA = null;
		try
		{
			if(checker.isEnumNotDefault(this, referenceA))
			{
				failer.failEnumNotDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

	@Test
	public void testEnumDefaultNoFail() {
		EFoo referenceA = EFoo.VALUE_A;
		if(checker.isEnumNotDefault(this, referenceA))
		{
			failer.failEnumNotDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testEnumDefaultChangedNoFail() {
		EFoo referenceA = EFoo.VALUE_B;
		checker.setEnumDefault(referenceA);
		if(checker.isEnumNotDefault(this, referenceA))
		{
			failer.failEnumNotDefault(this, "referenceA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testEnumChanged2DefaultNoFail() {
		EFoo referenceA = EFoo.VALUE_B;
		EBar referenceB = EBar.VALUE_A;
		checker.setEnumDefault(referenceA);
		checker.setEnumDefault(referenceB);
		{
			if(checker.isEnumNotDefault(this, referenceB))
			{
				failer.failEnumNotDefault(this, "referenceB");
			}
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test(expected=FailFastException.class)
	public void testEnumChanged2DefaultFail() {
		EFoo referenceA = EFoo.VALUE_A;
		EBar referenceB = EBar.VALUE_A;
		checker.setEnumDefault(referenceA);
		checker.setEnumDefault(EBar.VALUE_B);
		try
		{
			if(checker.isEnumNotDefault(this, referenceB))
			{
				failer.failEnumNotDefault(this, "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*EnumNotDefaultTest.testEnumNullFail: Enum 'referenceA'(null) is NOT default(null).*

*EnumNotDefaultTest.testEnumNotDefaultFailMessage: Enum 'referenceA'(EFoo.VALUE_B) is NOT default(EFoo.VALUE_A). Extra info goes here.*

*EnumNotDefaultTest.testEnumChanged2DefaultFail: Enum 'referenceB'(EBar.VALUE_A) is NOT default(EBar.VALUE_B).*

*EnumNotDefaultTest.testEnumNotDefaultFailNoMessage: Enum 'referenceA'(EFoo.VALUE_B) is NOT default(EFoo.VALUE_A).*
